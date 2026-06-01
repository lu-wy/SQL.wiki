using Microsoft.Data.SqlClient;
using Npgsql;
using Pgvector;
using System.Text;
using System.Text.Json;

class Program
{
    static async Task Main()
    {
        string pgConnString = "Host=localhost;Port=5432;Database=moviesdb;Username=postgres;Password=8807";
        string sqlConnString = "Server=localhost;Database=PGV;Integrated Security=True;TrustServerCertificate=True";
        
        using HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri("http://localhost:11434");
        
        Console.WriteLine("=== RAG dla modeli danych ===\n");
        
        // 1. Inicjalizacja tabeli
        await InitializeDatabase(pgConnString);
        
        // 2. Pobranie danych z SQL Server
        var models = await ReadModelsFromSqlServer(sqlConnString);
        Console.WriteLine($"Odczytano {models.Count} rekordów\n");
        
        // 3. Generowanie embeddingów i zapis
        await GenerateAndSaveEmbeddings(pgConnString, models, httpClient);
        
        // 4. Pętla pytań
        await AskQuestions(pgConnString, httpClient);
    }
    
    static async Task InitializeDatabase(string pgConnString)
    {
        await using var pgConn = new NpgsqlConnection(pgConnString);
        await pgConn.OpenAsync();
        
        // Włączenie rozszerzenia vector
        await new NpgsqlCommand("CREATE EXTENSION IF NOT EXISTS vector", pgConn).ExecuteNonQueryAsync();
        
        // Tworzenie tabeli z oryginalnymi nazwami kolumn
        await new NpgsqlCommand(@"
            CREATE TABLE IF NOT EXISTS rag_models (
                id SERIAL PRIMARY KEY,
                ModelName TEXT,
                TableName TEXT,
                Type TEXT,
                AttributeName TEXT,
                MeasureName TEXT,
                SourceColumn TEXT,
                FormatString TEXT,
                Description TEXT,
                Comment TEXT,
                embedding vector(768)
            )", pgConn).ExecuteNonQueryAsync();
        
        // Indeks HNSW dla szybkiego wyszukiwania
        await new NpgsqlCommand(@"
            CREATE INDEX IF NOT EXISTS idx_rag_models_embedding 
            ON rag_models USING hnsw (embedding vector_cosine_ops)", pgConn).ExecuteNonQueryAsync();
        
        Console.WriteLine("✅ Tabela i indeks HNSW gotowe\n");
    }
    
    static async Task<List<Dictionary<string, string>>> ReadModelsFromSqlServer(string sqlConnString)
    {
        var models = new List<Dictionary<string, string>>();
        
        using var sqlConn = new SqlConnection(sqlConnString);
        await sqlConn.OpenAsync();
        
        using var cmd = new SqlCommand("SELECT * FROM rag.Models", sqlConn);
        using var reader = await cmd.ExecuteReaderAsync();
        
        var columns = Enumerable.Range(0, reader.FieldCount).Select(i => reader.GetName(i)).ToArray();
        
        while (await reader.ReadAsync())
        {
            var row = new Dictionary<string, string>();
            foreach (var col in columns)
                row[col] = reader[col]?.ToString() ?? "";
            models.Add(row);
        }
        
        return models;
    }
    
    static async Task GenerateAndSaveEmbeddings(string pgConnString, List<Dictionary<string, string>> models, HttpClient httpClient)
    {
        await using var pgConn = new NpgsqlConnection(pgConnString);
        await pgConn.OpenAsync();
        
        Console.WriteLine("Generowanie embeddingów...");
        
        foreach (var model in models)
        {
            // Połącz wszystkie pola w jeden tekst
            var textToEmbed = string.Join(" ", model.Values);
            
            // Generowanie embeddingu
            var embedRequest = new { model = "nomic-embed-text", input = textToEmbed };
            var response = await httpClient.PostAsync("/api/embed", 
                new StringContent(JsonSerializer.Serialize(embedRequest), Encoding.UTF8, "application/json"));
            
            var responseContent = await response.Content.ReadAsStringAsync();
            using JsonDocument doc = JsonDocument.Parse(responseContent);
            var embedding = doc.RootElement.GetProperty("embeddings")[0];
            
            var embeddingVector = new float[embedding.GetArrayLength()];
            for (int i = 0; i < embeddingVector.Length; i++)
                embeddingVector[i] = (float)embedding[i].GetDouble();
            
            // Zapisz do Postgres z oryginalnymi nazwami kolumn
            var insertCmd = new NpgsqlCommand(@"
                INSERT INTO rag_models 
                (ModelName, TableName, Type, AttributeName, MeasureName, SourceColumn, FormatString, Description, Comment, embedding) 
                VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10::vector)", pgConn);
            
            insertCmd.Parameters.AddWithValue(model.ContainsKey("ModelName") ? model["ModelName"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("TableName") ? model["TableName"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("Type") ? model["Type"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("AttributeName") ? model["AttributeName"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("MeasureName") ? model["MeasureName"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("SourceColumn") ? model["SourceColumn"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("FormatString") ? model["FormatString"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("Description") ? model["Description"] : "");
            insertCmd.Parameters.AddWithValue(model.ContainsKey("Comment") ? model["Comment"] : "");
            insertCmd.Parameters.AddWithValue(embeddingVector);
            
            await insertCmd.ExecuteNonQueryAsync();
            Console.Write(".");
        }
        
        Console.WriteLine("\n✅ Embeddingi wygenerowane i zapisane\n");
    }
    
    static async Task AskQuestions(string pgConnString, HttpClient httpClient)
    {
        await using var pgConn = new NpgsqlConnection(pgConnString);
        await pgConn.OpenAsync();
        
        while (true)
        {
            Console.Write("🔍 Pytanie (exit = koniec): ");
            string query = Console.ReadLine();
            if (string.IsNullOrWhiteSpace(query) || query.ToLower() == "exit") break;
            
            // Embedowanie pytania
            var embedRequest = new { model = "nomic-embed-text", input = query };
            var response = await httpClient.PostAsync("/api/embed", 
                new StringContent(JsonSerializer.Serialize(embedRequest), Encoding.UTF8, "application/json"));
            
            var responseContent = await response.Content.ReadAsStringAsync();
            using JsonDocument doc = JsonDocument.Parse(responseContent);
            var embedding = doc.RootElement.GetProperty("embeddings")[0];
            
            var queryVector = new float[embedding.GetArrayLength()];
            for (int i = 0; i < queryVector.Length; i++)
                queryVector[i] = (float)embedding[i].GetDouble();
            
            // Wyszukiwanie podobnych (indeks HNSW używany automatycznie)
            var searchCmd = new NpgsqlCommand(@"
                SELECT ModelName, AttributeName, MeasureName, Description, 
                       1 - (embedding <=> $1::vector) AS similarity
                FROM rag_models
                ORDER BY embedding <=> $1::vector
                LIMIT 3", pgConn);
            
            searchCmd.Parameters.AddWithValue(queryVector);
            
            var results = new List<string>();
            using var searchReader = await searchCmd.ExecuteReaderAsync();
            
            while (await searchReader.ReadAsync())
            {
                var modelName = searchReader.GetString(0);
                var attributeName = searchReader.GetString(1);
                var measureName = searchReader.GetString(2);
                
                results.Add($"- {modelName} / {attributeName} / {measureName}");
                Console.WriteLine($"\n📊 Znaleziono: {modelName} - {attributeName} (podob: {searchReader.GetDouble(4):P1})");
                
                if (!searchReader.IsDBNull(3))
                    Console.WriteLine($"   Opis: {searchReader.GetString(3)}");
            }
            
            if (results.Count == 0)
            {
                Console.WriteLine("❌ Nic nie znaleziono\n");
                continue;
            }
            
            // Zapytaj LLM o odpowiedź
            var prompt = $"Na podstawie tych danych:\n{string.Join("\n", results)}\n\nOdpowiedz na pytanie: {query}\n\nKrótka odpowiedź po polsku.";
            
            var chatRequest = new { model = "llama3.1", prompt = prompt, stream = false };
            var chatResponse = await httpClient.PostAsync("/api/generate", 
                new StringContent(JsonSerializer.Serialize(chatRequest), Encoding.UTF8, "application/json"));
            
            var chatContent = await chatResponse.Content.ReadAsStringAsync();
            using JsonDocument chatDoc = JsonDocument.Parse(chatContent);
            
            Console.WriteLine($"\n💬 Odpowiedź: {chatDoc.RootElement.GetProperty("response").GetString()}\n");
            Console.WriteLine(new string('=', 80) + "\n");
        }
    }
}