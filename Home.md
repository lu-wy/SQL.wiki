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
        httpClient.Timeout = TimeSpan.FromSeconds(120);
        
        Console.WriteLine("=== RAG dla modeli danych (Snowflake Arctic Embed 2) ===\n");
        
        await InitializeDatabase(pgConnString);
        var models = await ReadModelsFromSqlServer(sqlConnString);
        Console.WriteLine($"Odczytano {models.Count} rekordów\n");
        
        await GenerateAndSaveEmbeddings(pgConnString, models, httpClient);
        await AskQuestions(pgConnString, httpClient);
    }
    
    static async Task InitializeDatabase(string pgConnString)
    {
        await using var pgConn = new NpgsqlConnection(pgConnString);
        await pgConn.OpenAsync();
        
        await new NpgsqlCommand("CREATE EXTENSION IF NOT EXISTS vector", pgConn).ExecuteNonQueryAsync();
        
        // Arctic Embed 2.0 daje embedding 1024 wymiarów
        await new NpgsqlCommand(@"
            DROP TABLE IF EXISTS rag_models;
            CREATE TABLE rag_models (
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
                embedding vector(1024)
            )", pgConn).ExecuteNonQueryAsync();
        
        await new NpgsqlCommand(@"
            CREATE INDEX IF NOT EXISTS idx_rag_models_embedding 
            ON rag_models USING hnsw (embedding vector_cosine_ops)", pgConn).ExecuteNonQueryAsync();
        
        Console.WriteLine("✅ Tabela i indeks HNSW gotowe (wymiar 1024)\n");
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
        
        Console.WriteLine("Generowanie embeddingów z Arctic Embed 2.0...");
        
        foreach (var model in models)
        {
            var measureName = model.GetValueOrDefault("MeasureName", "");
            var attributeName = model.GetValueOrDefault("AttributeName", "");
            var modelName = model.GetValueOrDefault("ModelName", "");
            var sourceColumn = model.GetValueOrDefault("SourceColumn", "");
            var description = model.GetValueOrDefault("Description", "");
            var formatString = model.GetValueOrDefault("FormatString", "");
            var comment = model.GetValueOrDefault("Comment", "");
            
            // Buduj naturalny tekst dla rekordu
            string content;
            if (!string.IsNullOrEmpty(measureName))
            {
                content = $"{measureName} is a measure";
                if (!string.IsNullOrEmpty(modelName))
                    content += $" in the {modelName} model";
                if (!string.IsNullOrEmpty(sourceColumn))
                    content += $", coming from the {sourceColumn} column";
                if (!string.IsNullOrEmpty(description))
                    content += $". {description}";
                if (!string.IsNullOrEmpty(formatString))
                    content += $" Format: {formatString}.";
                if (!string.IsNullOrEmpty(comment))
                    content += $" {comment}";
            }
            else if (!string.IsNullOrEmpty(attributeName))
            {
                content = $"{attributeName} is an attribute";
                if (!string.IsNullOrEmpty(modelName))
                    content += $" in the {modelName} model";
                if (!string.IsNullOrEmpty(sourceColumn))
                    content += $", stored in {sourceColumn} column";
                if (!string.IsNullOrEmpty(description))
                    content += $". {description}";
            }
            else
            {
                content = $"{modelName} {description}";
            }
            
            // KLUCZOWE: dodaj prefix "passage: " dla dokumentów
            string textToEmbed = $"passage: {content}";
            
            var embedRequest = new { model = "snowflake-arctic-embed2:568m", input = textToEmbed };
            var response = await httpClient.PostAsync("/api/embed", 
                new StringContent(JsonSerializer.Serialize(embedRequest), Encoding.UTF8, "application/json"));
            
            if (!response.IsSuccessStatusCode)
            {
                Console.WriteLine($"❌ Błąd embeddingu: {response.StatusCode}");
                continue;
            }
            
            var responseContent = await response.Content.ReadAsStringAsync();
            using JsonDocument doc = JsonDocument.Parse(responseContent);
            var embedding = doc.RootElement.GetProperty("embeddings")[0];
            
            var embeddingVector = new float[embedding.GetArrayLength()];
            for (int i = 0; i < embeddingVector.Length; i++)
                embeddingVector[i] = (float)embedding[i].GetDouble();
            
            var insertCmd = new NpgsqlCommand(@"
                INSERT INTO rag_models 
                (ModelName, TableName, Type, AttributeName, MeasureName, SourceColumn, FormatString, Description, Comment, embedding) 
                VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10::vector)", pgConn);
            
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("ModelName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("TableName", ""));
            insertCmd.Parameters.AddWithValue(model.GetValueOrDefault("Type", ""));
            insertCmd.Parameters.AddWithValue(attributeName);
            insertCmd.Parameters.AddWithValue(measureName);
            insertCmd.Parameters.AddWithValue(sourceColumn);
            insertCmd.Parameters.AddWithValue(formatString);
            insertCmd.Parameters.AddWithValue(description);
            insertCmd.Parameters.AddWithValue(comment);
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
            
            // KLUCZOWE: dodaj prefix "query: " dla pytania
            string textToEmbed = $"query: {query}";
            
            var embedRequest = new { model = "snowflake-arctic-embed2:568m", input = textToEmbed };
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
            
            // Znajdź 5 najbardziej podobnych rekordów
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
                var similarity = searchReader.GetDouble(9);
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
                    ["Similarity"] = similarity.ToString("P1")
                };
                
                results.Add(result);
                
                context.AppendLine($"=== REKORD {results.Count} (podobieństwo: {result["Similarity"]}) ===");
                context.AppendLine($"Model: {result["ModelName"]}");
                context.AppendLine($"Tabela: {result["TableName"]}");
                context.AppendLine($"Typ: {result["Type"]}");
                context.AppendLine($"Atrybut: {result["AttributeName"]}");
                context.AppendLine($"Miara: {result["MeasureName"]}");
                context.AppendLine($"Źródło: {result["SourceColumn"]}");
                context.AppendLine($"Format: {result["FormatString"]}");
                context.AppendLine($"Opis: {result["Description"]}");
                context.AppendLine($"Komentarz: {result["Comment"]}");
                context.AppendLine();
                
                Console.WriteLine($"📊 Znaleziono: {(!string.IsNullOrEmpty(result["MeasureName"]) ? result["MeasureName"] : result["AttributeName"])} (podob: {result["Similarity"]})");
            }
            
            if (results.Count == 0)
            {
                Console.WriteLine("❌ Nic nie znaleziono\n");
                continue;
            }
            
            // LLM odpowiada po polsku
            var prompt = $@"
Jesteś asystentem ds. modelowania danych. Odpowiadaj w języku POLSKIM.

KONTEKST Z BAZY DANYCH:
{context}

PYTANIE UŻYTKOWNIKA: {query}

ODPOWIEDZ na pytanie użytkownika korzystając TYLKO z powyższego kontekstu.
Jeśli pytanie dotyczy konkretnej miary lub atrybutu - opisz ją/jego.
Jeśli pytanie o źródło danych - wskaż SourceColumn.
Odpowiadaj zwięźle i pomocnie.";

            var generateRequest = new 
            { 
                model = "llama3.1:8b",  // lub inny model generatywny
                prompt = prompt, 
                stream = false,
                options = new { temperature = 0.3 }
            };
            
            var llmResponse = await httpClient.PostAsync("/api/generate",
                new StringContent(JsonSerializer.Serialize(generateRequest), Encoding.UTF8, "application/json"));
            
            if (llmResponse.IsSuccessStatusCode)
            {
                var llmContent = await llmResponse.Content.ReadAsStringAsync();
                using JsonDocument llmDoc = JsonDocument.Parse(llmContent);
                if (llmDoc.RootElement.TryGetProperty("response", out JsonElement answer))
                {
                    Console.WriteLine($"\n💬 Odpowiedź:\n{answer.GetString()}\n");
                }
            }
            else
            {
                var error = await llmResponse.Content.ReadAsStringAsync();
                Console.WriteLine($"❌ Błąd LLM ({llmResponse.StatusCode}): {error}");
                Console.WriteLine("\n⚠️ Znalezione dane bez odpowiedzi LLM:");
                Console.WriteLine(context.ToString());
            }
            
            Console.WriteLine(new string('=', 80));
            Console.WriteLine();
        }
    }
}

public static class DictionaryExtensions
{
    public static string GetValueOrDefault(this Dictionary<string, string> dict, string key, string defaultValue)
    {
        return dict.TryGetValue(key, out var value) ? value : defaultValue;
    }
}