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
        
        await new NpgsqlCommand("CREATE EXTENSION IF NOT EXISTS vector", pgConn).ExecuteNonQueryAsync();
        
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
            // Embedujemy WSZYSTKIE kolumny - nie wiemy o co user zapyta
            var textToEmbed = $@"
ModelName: {model.GetValueOrDefault("ModelName", "")}
TableName: {model.GetValueOrDefault("TableName", "")}
Type: {model.GetValueOrDefault("Type", "")}
AttributeName: {model.GetValueOrDefault("AttributeName", "")}
MeasureName: {model.GetValueOrDefault("MeasureName", "")}
SourceColumn: {model.GetValueOrDefault("SourceColumn", "")}
FormatString: {model.GetValueOrDefault("FormatString", "")}
Description: {model.GetValueOrDefault("Description", "")}
Comment: {model.GetValueOrDefault("Comment", "")}";
            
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
            
            // Zapisz do Postgres
            var insertCmd = new NpgsqlCommand(@"
                INSERT INTO rag_models 
                (ModelName, TableName, Type, AttributeName, MeasureName, SourceColumn, FormatString, Description, Comment, embedding) 
                VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10::vector)", pgConn);
            
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("ModelName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("TableName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("Type", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("AttributeName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("MeasureName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("SourceColumn", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("FormatString", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("Description", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("Comment", ""));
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
            
            Console.WriteLine("\n🤔 Szukam odpowiedzi...\n");
            
            // Embedowanie pytania
            var embedRequest = new { model = "nomic-embed-text", input = query };
            var response = await httpClient.PostAsync("/api/embed", 
                new StringContent(JsonSerializer.Serialize(embedRequest), Encoding.UTF8, "application/json"));
            
            if (!response.IsSuccessStatusCode)
            {
                Console.WriteLine("❌ Błąd generowania embeddingu");
                continue;
            }
            
            var responseContent = await response.Content.ReadAsStringAsync();
            using JsonDocument doc = JsonDocument.Parse(responseContent);
            var embedding = doc.RootElement.GetProperty("embeddings")[0];
            
            var queryVector = new float[embedding.GetArrayLength()];
            for (int i = 0; i < queryVector.Length; i++)
                queryVector[i] = (float)embedding[i].GetDouble();
            
            // Znajdź 5 najbardziej podobnych rekordów i zwróć WSZYSTKIE kolumny
            var searchCmd = new NpgsqlCommand(@"
                SELECT 
                    ModelName, TableName, Type, AttributeName, MeasureName, 
                    SourceColumn, FormatString, Description, Comment,
                    1 - (embedding <=> $1::vector) AS similarity
                FROM rag_models
                ORDER BY embedding <=> $1::vector
                LIMIT 5", pgConn);
            
            searchCmd.Parameters.AddWithValue(queryVector);
            
            var context = new StringBuilder();
            var results = new List<Dictionary<string, string>>();
            
            using var searchReader = await searchCmd.ExecuteReaderAsync();
            
            while (await searchReader.ReadAsync())
            {
                var result = new Dictionary<string, string>
                {
                    ["ModelName"] = searchReader.IsDBNull(0) ? "" : searchReader.GetString(0),
                    ["TableName"] = searchReader.IsDBNull(1) ? "" : searchReader.GetString(1),
                    ["Type"] = searchReader.IsDBNull(2) ? "" : searchReader.GetString(2),
                    ["AttributeName"] = searchReader.IsDBNull(3) ? "" : searchReader.GetString(3),
                    ["MeasureName"] = searchReader.IsDBNull(4) ? "" : searchReader.GetString(4),
                    ["SourceColumn"] = searchReader.IsDBNull(5) ? "" : searchReader.GetString(5),
                    ["FormatString"] = searchReader.IsDBNull(6) ? "" : searchReader.GetString(6),
                    ["Description"] = searchReader.IsDBNull(7) ? "" : searchReader.GetString(7),
                    ["Comment"] = searchReader.IsDBNull(8) ? "" : searchReader.GetString(8),
                    ["Similarity"] = searchReader.GetDouble(9).ToString("P1")
                };
                
                results.Add(result);
                
                // Buduj kontekst dla LLM
                context.AppendLine($"=== Rekord {results.Count} (podobieństwo: {result["Similarity"]}) ===");
                context.AppendLine($"ModelName: {result["ModelName"]}");
                context.AppendLine($"TableName: {result["TableName"]}");
                context.AppendLine($"Type: {result["Type"]}");
                context.AppendLine($"AttributeName: {result["AttributeName"]}");
                context.AppendLine($"MeasureName: {result["MeasureName"]}");
                context.AppendLine($"SourceColumn: {result["SourceColumn"]}");
                context.AppendLine($"FormatString: {result["FormatString"]}");
                context.AppendLine($"Description: {result["Description"]}");
                context.AppendLine($"Comment: {result["Comment"]}");
                context.AppendLine();
                
                Console.WriteLine($"📊 Znaleziono: {result["MeasureName"]}{result["AttributeName"]} (podob: {result["Similarity"]})");
            }
            
            if (results.Count == 0)
            {
                Console.WriteLine("❌ Nic nie znaleziono\n");
                continue;
            }
            
            Console.WriteLine($"\n📋 Przekazuję do LLM {results.Count} rekordów\n");
            
            // LLM dostaje CAŁY kontekst i może odpowiedzieć na wszystko
            var prompt = $@"
Jesteś asystentem ds. modelowania danych. Odpowiadaj na pytania na podstawie DOSTARCZONEGO KONTEKSTU.

KONTEKST (dane z bazy modeli):
{context}

PYTANIE UŻYTKOWNIKA: {query}

ZASADY:
1. Odpowiadaj TYLKO na podstawie powyższego kontekstu
2. Jeśli pytanie dotyczy miary - podaj jej nazwę, opis, source column itp.
3. Jeśli pytanie o model - wymień wszystkie miary/atrybuty z tego modelu
4. Jeśli pytanie o źródło danych - wskaż SourceColumn
5. Jeśli kontekst nie zawiera odpowiedzi - napisz "Nie mam takich informacji w bazie danych"
6. Odpowiadaj w języku POLSKIM
7. Bądź konkretny i pomocny

ODPOWIEDŹ:";
            
            var generateRequest = new 
            { 
                model = "llama3.1",
                prompt = prompt, 
                stream = false,
                options = new { temperature = 0.3, num_predict = 1000 }
            };
            
            var llmResponse = await httpClient.PostAsync("/api/generate", 
                new StringContent(JsonSerializer.Serialize(generateRequest), Encoding.UTF8, "application/json"));
            
            if (!llmResponse.IsSuccessStatusCode)
            {
                var error = await llmResponse.Content.ReadAsStringAsync();
                Console.WriteLine($"❌ Błąd LLM ({llmResponse.StatusCode}): {error}");
                Console.WriteLine("\n⚠️ Pokazuję znalezione dane bez LLM:");
                Console.WriteLine(context.ToString());
            }
            else
            {
                var llmContent = await llmResponse.Content.ReadAsStringAsync();
                using JsonDocument llmDoc = JsonDocument.Parse(llmContent);
                if (llmDoc.RootElement.TryGetProperty("response", out JsonElement answer))
                {
                    Console.WriteLine($"💬 Odpowiedź:\n{answer.GetString()}\n");
                }
            }
            
            Console.WriteLine(new string('=', 80));
            Console.WriteLine();
        }
    }
}

// Helper do bezpiecznego pobierania wartości z Dictionary
public static class DictionaryExtensions
{
    public static string GetValueOrDefault(this Dictionary<string, string> dict, string key, string defaultValue)
    {
        return dict.ContainsKey(key) ? dict[key] : defaultValue;
    }
}