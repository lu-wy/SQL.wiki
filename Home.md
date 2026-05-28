using Microsoft.Data.SqlClient;
using Npgsql;
using Pgvector;
using System.Text;
using System.Text.Json;

class Program
{
    static async Task Main()
    {
        // ========== KONFIGURACJA POŁĄCZEŃ ==========
        string pgConnString = "Host=localhost;Port=5432;Database=moviesdb;Username=postgres;Password=1234";
        string sqlConnString = "Server=localhost;Database=PGV;Integrated Security=True;TrustServerCertificate=True";
        string ollamaUrl = "http://localhost:11434";

        using HttpClient httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri(ollamaUrl);
        httpClient.Timeout = TimeSpan.FromSeconds(120);

        Console.WriteLine("=== System wyszukiwania filmów (HYBRYDOWY WEIGHTED SEARCH + OBJECTS LOOKUP) ===");
        Console.WriteLine();

        // ========== 1. INICJALIZACJA TABEL W POSTGRES ==========
        await InitializePostgresTables(pgConnString);
        Console.WriteLine();

        // ========== 2. ODCZYT DANYCH Z SQL SERVER (movies2) ==========
        var movies = await ReadMoviesFromSqlServer(sqlConnString);
        Console.WriteLine($"Odczytano {movies.Count} filmów z SQL Server (tabela movies2)");
        Console.WriteLine();

        // ========== 3. GENEROWANIE EMBEDDINGÓW DLA FILMÓW ==========
        Console.WriteLine("Generowanie embeddingów dla filmów...");
        int processed = 0;

        foreach (var movie in movies)
        {
            processed++;
            Console.Write($"[{processed}/{movies.Count}] {movie.Title}... ");

            try
            {
                var embedRequest = new { model = "nomic-embed-text", input = movie.Overview };
                var json = JsonSerializer.Serialize(embedRequest);
                var requestContent = new StringContent(json, Encoding.UTF8, "application/json");
                var response = await httpClient.PostAsync("/api/embed", requestContent);

                if (!response.IsSuccessStatusCode)
                {
                    Console.WriteLine($"BŁĄD HTTP: {response.StatusCode}");
                    continue;
                }

                var responseContent = await response.Content.ReadAsStringAsync();
                using JsonDocument doc = JsonDocument.Parse(responseContent);
                JsonElement root = doc.RootElement;
                var embeddings = root.GetProperty("embeddings");
                var firstEmbedding = embeddings[0];

                var embeddingVector = new float[firstEmbedding.GetArrayLength()];
                for (int i = 0; i < embeddingVector.Length; i++)
                {
                    embeddingVector[i] = (float)firstEmbedding[i].GetDouble();
                }

                await SaveMovieToPostgres(pgConnString, movie.Title, movie.Overview, movie.Genres, movie.ObjId, embeddingVector);
                Console.WriteLine($"zapisano (objId: {movie.ObjId})");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"BŁĄD: {ex.Message}");
            }
        }

        Console.WriteLine();
        Console.WriteLine("✅ Gotowe! Wszystkie embeddingi filmów zapisane.");
        Console.WriteLine();

        // ========== 3.5. WCZYTANIE GATUNKÓW Z SQL SERVER I GENEROWANIE EMBEDDINGÓW ==========
        Console.WriteLine("Wczytywanie gatunków z SQL Server i generowanie embeddingów...");

        var sqlGenres = await ReadGenresFromSqlServer(sqlConnString);
        Console.WriteLine($"Odczytano {sqlGenres.Count} gatunków z SQL Server (tabela genresDetails)");

        if (sqlGenres.Count == 0)
        {
            Console.WriteLine("⚠️ Brak gatunków w tabeli genresDetails w SQL Server!");
            Console.WriteLine("Naciśnij dowolny klawisz aby zakończyć...");
            Console.ReadKey();
            return;
        }

        Console.WriteLine("Generowanie embeddingów dla gatunków...");

        foreach (var genre in sqlGenres)
        {
            Console.Write($"   {genre.Name}... ");

            try
            {
                var embedRequest = new { model = "nomic-embed-text", input = genre.Description };
                var json = JsonSerializer.Serialize(embedRequest);
                var requestContent = new StringContent(json, Encoding.UTF8, "application/json");
                var response = await httpClient.PostAsync("/api/embed", requestContent);

                if (!response.IsSuccessStatusCode)
                {
                    Console.WriteLine($"BŁĄD HTTP: {response.StatusCode}");
                    continue;
                }

                var responseContent = await response.Content.ReadAsStringAsync();
                using JsonDocument doc = JsonDocument.Parse(responseContent);
                JsonElement root = doc.RootElement;
                var embeddings = root.GetProperty("embeddings");
                var firstEmbedding = embeddings[0];

                var embeddingVector = new float[firstEmbedding.GetArrayLength()];
                for (int i = 0; i < embeddingVector.Length; i++)
                {
                    embeddingVector[i] = (float)firstEmbedding[i].GetDouble();
                }

                await SaveGenreToPostgres(pgConnString, genre.Name, genre.Description, embeddingVector);
                Console.WriteLine("zapisano");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"BŁĄD: {ex.Message}");
            }
        }

        Console.WriteLine();
        Console.WriteLine("✅ Gotowe! Wszystkie embeddingi gatunków zapisane.");
        Console.WriteLine();

        // ========== 3.6. WCZYTANIE OBIEKTÓW Z SQL SERVER ==========
        Console.WriteLine("Wczytywanie obiektów z SQL Server...");

        var sqlObjects = await ReadObjectsFromSqlServer(sqlConnString);
        Console.WriteLine($"Odczytano {sqlObjects.Count} obiektów z SQL Server (tabela objects)");

        Console.WriteLine("Zapisywanie obiektów do PostgreSQL...");

        foreach (var obj in sqlObjects)
        {
            Console.Write($"   {obj.Keyword} (objId: {obj.ObjId})... ");
            await SaveObjectToPostgres(pgConnString, obj.ObjId, obj.Keyword);
            Console.WriteLine("zapisano");
        }

        Console.WriteLine();
        Console.WriteLine("✅ Gotowe! Wszystkie obiekty zapisane.");
        Console.WriteLine();
        Console.WriteLine("Teraz możesz zadawać pytania o filmy (hybrydowy weighted search + lookup po objId)!");
        Console.WriteLine();

        // ========== 4. PĘTLA ZAPYTAŃ ==========
        while (true)
        {
            Console.Write("🔍 Twoje pytanie (wpisz 'exit' aby zakończyć): ");
            string query = Console.ReadLine();

            if (string.IsNullOrWhiteSpace(query) || query.ToLower() == "exit")
                break;

            Console.WriteLine();
            Console.WriteLine("🤔 Przetwarzam pytanie...");

            // SPRAWDZENIE CZY TO ZAPYTANIE O KEYWORD (np. "keyword cat" lub "object cat")
            var keywordMatch = System.Text.RegularExpressions.Regex.Match(query.ToLower(), @"(?:keyword|object)\s+(\w+)");

            if (keywordMatch.Success)
            {
                string keyword = keywordMatch.Groups[1].Value;
                Console.WriteLine($"   🔍 Wykryto zapytanie o słowo kluczowe: '{keyword}' – używam dokładnego dopasowania (100%)");

                var exactMatch = await GetMovieByKeyword(pgConnString, keyword);

                if (exactMatch != null)
                {
                    Console.WriteLine($"🎯 ZNALEZIONO FILM (dopasowanie 100% przez objId):");
                    Console.WriteLine($"   • {exactMatch.Title} (objId: {exactMatch.ObjId})");
                    Console.WriteLine($"     Gatunki: {exactMatch.Genres}");
                    Console.WriteLine();

                    var prompt = $"User asked for movies related to keyword '{keyword}'. " +
                                 $"Based on exact object mapping (100% match), recommend this movie: {exactMatch.Title}. " +
                                 $"Explain why this movie is associated with '{keyword}'. Answer in English. Keep it short.";

                    var chatRequest = new { model = "llama3.1", prompt = prompt, stream = false, options = new { temperature = 0.7, max_tokens = 300 } };
                    var chatJson = JsonSerializer.Serialize(chatRequest);
                    var chatRequestContent = new StringContent(chatJson, Encoding.UTF8, "application/json");
                    var chatResponse = await httpClient.PostAsync("/api/generate", chatRequestContent);
                    var chatResponseContent = await chatResponse.Content.ReadAsStringAsync();

                    using JsonDocument chatDoc = JsonDocument.Parse(chatResponseContent);
                    if (chatDoc.RootElement.TryGetProperty("response", out JsonElement responseElement))
                    {
                        Console.WriteLine("💬 Odpowiedź:");
                        Console.WriteLine(responseElement.GetString());
                    }
                }
                else
                {
                    Console.WriteLine($"❌ Nie znaleziono filmu przypisanego do słowa kluczowego '{keyword}'.");
                }
                Console.WriteLine();
                Console.WriteLine(new string('=', 80));
                Console.WriteLine();
                continue;
            }

            // STANDARDOWE WYSZUKIWANIE HYBRYDOWE (dla zwykłych pytań)
            try
            {
                var embedRequest = new { model = "nomic-embed-text", input = query };
                var json = JsonSerializer.Serialize(embedRequest);
                var requestContent = new StringContent(json, Encoding.UTF8, "application/json");
                var queryResponse = await httpClient.PostAsync("/api/embed", requestContent);

                if (!queryResponse.IsSuccessStatusCode)
                {
                    Console.WriteLine("❌ Błąd generowania embeddingu dla pytania.");
                    Console.WriteLine();
                    continue;
                }

                var responseContent = await queryResponse.Content.ReadAsStringAsync();
                using JsonDocument doc = JsonDocument.Parse(responseContent);
                JsonElement root = doc.RootElement;
                var embeddings = root.GetProperty("embeddings");
                var firstEmbedding = embeddings[0];

                var queryVector = new float[firstEmbedding.GetArrayLength()];
                for (int i = 0; i < queryVector.Length; i++)
                {
                    queryVector[i] = (float)firstEmbedding[i].GetDouble();
                }

                Console.WriteLine($"   ✅ Wygenerowano embedding ({queryVector.Length} wymiarów)");

                var hybridResults = await HybridWeightedSearch(pgConnString, queryVector, 5, query);
                var similarMovies = hybridResults.Item1;
                var matchedGenres = hybridResults.Item2;

                if (similarMovies.Count == 0)
                {
                    Console.WriteLine("❌ Nie znaleziono podobnych filmów.");
                    Console.WriteLine();
                    continue;
                }

                if (matchedGenres.Count > 0)
                {
                    Console.WriteLine($"🎭 Dopasowane gatunki (na podstawie embeddingu):");
                    foreach (var genre in matchedGenres)
                    {
                        Console.WriteLine($"   • {genre.Name} (podobieństwo: {genre.Similarity:P1})");
                    }
                    Console.WriteLine();
                }

                Console.WriteLine($"📊 Znaleziono {similarMovies.Count} filmów:");
                foreach (var movie in similarMovies)
                {
                    Console.WriteLine($"   • {movie.Title} (weighted score: {movie.WeightedScore:P1})");
                    if (!string.IsNullOrEmpty(movie.Genres))
                        Console.WriteLine($"     Gatunki: {movie.Genres}");
                }
                Console.WriteLine();

                var titles = string.Join(", ", similarMovies.Select(m => m.Title));
                var genreInfo = matchedGenres.Count > 0 ? $"\n\nThe user's query best matches these genres: {string.Join(", ", matchedGenres.Select(g => g.Name))}." : "";

                var prompt = $"User asked: '{query}'.{genreInfo}\n\nBased on hybrid search, recommend these movies: {titles}. " +
                             $"Explain why each movie fits the query. Answer in English. Keep it short (max 300 words).";

                var chatRequest = new { model = "llama3.1", prompt = prompt, stream = false, options = new { temperature = 0.7, max_tokens = 400 } };
                var chatJson = JsonSerializer.Serialize(chatRequest);
                var chatRequestContent = new StringContent(chatJson, Encoding.UTF8, "application/json");
                var chatResponse = await httpClient.PostAsync("/api/generate", chatRequestContent);
                var chatResponseContent = await chatResponse.Content.ReadAsStringAsync();

                using JsonDocument chatDoc = JsonDocument.Parse(chatResponseContent);
                if (chatDoc.RootElement.TryGetProperty("response", out JsonElement responseElement))
                {
                    Console.WriteLine("💬 Odpowiedź:");
                    Console.WriteLine(responseElement.GetString());
                }

                Console.WriteLine();
                Console.WriteLine(new string('=', 80));
                Console.WriteLine();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❌ BŁĄD: {ex.Message}");
                Console.WriteLine();
            }
        }

        Console.WriteLine("👋 Do widzenia!");
    }

    // ========== METODY POMOCNICZE ==========

    static async Task InitializePostgresTables(string connectionString)
    {
        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        using var enableExtCmd = new NpgsqlCommand("CREATE EXTENSION IF NOT EXISTS vector", connection);
        await enableExtCmd.ExecuteNonQueryAsync();
        Console.WriteLine("✅ Rozszerzenie pgvector włączone");

        int vectorDimensions = 768;

        string createMoviesSql = $@"
            CREATE TABLE IF NOT EXISTS movies2 (
                id SERIAL PRIMARY KEY,
                title TEXT NOT NULL,
                overview TEXT,
                genres TEXT,
                objId INT UNIQUE,
                embedding vector({vectorDimensions})
            )";
        using var createMoviesCmd = new NpgsqlCommand(createMoviesSql, connection);
        await createMoviesCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"✅ Tabela movies2 utworzona (z objId)");

        string createGenresSql = $@"
            CREATE TABLE IF NOT EXISTS genresDetails (
                id SERIAL PRIMARY KEY,
                name TEXT NOT NULL UNIQUE,
                description TEXT,
                embedding vector({vectorDimensions})
            )";
        using var createGenresCmd = new NpgsqlCommand(createGenresSql, connection);
        await createGenresCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"✅ Tabela genresDetails utworzona");

        string createObjectsSql = $@"
            CREATE TABLE IF NOT EXISTS objects (
                objId INT PRIMARY KEY,
                keyword TEXT NOT NULL
            )";
        using var createObjectsCmd = new NpgsqlCommand(createObjectsSql, connection);
        await createObjectsCmd.ExecuteNonQueryAsync();
        Console.WriteLine($"✅ Tabela objects utworzona");

        string createIndexMovies = @"
            CREATE INDEX IF NOT EXISTS movies2_embedding_idx ON movies2 USING hnsw (embedding vector_cosine_ops)";
        using var createIndexMoviesCmd = new NpgsqlCommand(createIndexMovies, connection);
        await createIndexMoviesCmd.ExecuteNonQueryAsync();

        string createIndexGenres = @"
            CREATE INDEX IF NOT EXISTS genresDetails_embedding_idx ON genresDetails USING hnsw (embedding vector_cosine_ops)";
        using var createIndexGenresCmd = new NpgsqlCommand(createIndexGenres, connection);
        await createIndexGenresCmd.ExecuteNonQueryAsync();

        Console.WriteLine("✅ Indeksy HNSW utworzone");
    }

    static async Task<List<Movie>> ReadMoviesFromSqlServer(string connectionString)
    {
        var movies = new List<Movie>();

        using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync();

        string query = @"
            SELECT 
                title, 
                overview, 
                COALESCE(genres, '') as genres,
                objId
            FROM movies2 
            WHERE overview IS NOT NULL AND overview != ''";

        using var command = new SqlCommand(query, connection);
        using var reader = await command.ExecuteReaderAsync();

        while (await reader.ReadAsync())
        {
            movies.Add(new Movie
            {
                Title = reader.GetString(0),
                Overview = reader.GetString(1),
                Genres = reader.GetString(2),
                ObjId = reader.GetInt32(3)
            });
        }

        return movies;
    }

    static async Task<List<GenreDetail>> ReadGenresFromSqlServer(string connectionString)
    {
        var genres = new List<GenreDetail>();

        using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync();

        string query = @"
            SELECT 
                name, 
                COALESCE(description, '') as description 
            FROM genresDetails 
            WHERE name IS NOT NULL";

        using var command = new SqlCommand(query, connection);
        using var reader = await command.ExecuteReaderAsync();

        while (await reader.ReadAsync())
        {
            genres.Add(new GenreDetail
            {
                Name = reader.GetString(0),
                Description = reader.GetString(1)
            });
        }

        return genres;
    }

    static async Task<List<ObjectItem>> ReadObjectsFromSqlServer(string connectionString)
    {
        var objects = new List<ObjectItem>();

        using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync();

        string query = "SELECT objId, keyword FROM objects ORDER BY objId";
        using var command = new SqlCommand(query, connection);
        using var reader = await command.ExecuteReaderAsync();

        while (await reader.ReadAsync())
        {
            objects.Add(new ObjectItem
            {
                ObjId = reader.GetInt32(0),
                Keyword = reader.GetString(1)
            });
        }

        return objects;
    }

    static async Task SaveMovieToPostgres(string connectionString, string title, string overview, string genres, int objId, float[] embedding)
    {
        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        string sql = "INSERT INTO movies2 (title, overview, genres, objId, embedding) VALUES ($1, $2, $3, $4, $5::vector)";
        await using var cmd = new NpgsqlCommand(sql, connection);

        cmd.Parameters.AddWithValue(title);
        cmd.Parameters.AddWithValue(overview);
        cmd.Parameters.AddWithValue(genres ?? "");
        cmd.Parameters.AddWithValue(objId);
        cmd.Parameters.AddWithValue(embedding);

        await cmd.ExecuteNonQueryAsync();
    }

    static async Task SaveGenreToPostgres(string connectionString, string name, string description, float[] embedding)
    {
        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        string sql = @"
            INSERT INTO genresDetails (name, description, embedding) 
            VALUES ($1, $2, $3::vector)
            ON CONFLICT (name) 
            DO UPDATE SET 
                description = EXCLUDED.description,
                embedding = EXCLUDED.embedding";

        await using var cmd = new NpgsqlCommand(sql, connection);
        cmd.Parameters.AddWithValue(name);
        cmd.Parameters.AddWithValue(description ?? "");
        cmd.Parameters.AddWithValue(embedding);

        await cmd.ExecuteNonQueryAsync();
    }

    static async Task SaveObjectToPostgres(string connectionString, int objId, string keyword)
    {
        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        string sql = "INSERT INTO objects (objId, keyword) VALUES ($1, $2) ON CONFLICT (objId) DO NOTHING";
        await using var cmd = new NpgsqlCommand(sql, connection);
        cmd.Parameters.AddWithValue(objId);
        cmd.Parameters.AddWithValue(keyword);

        await cmd.ExecuteNonQueryAsync();
    }

    static async Task<MovieExactMatch> GetMovieByKeyword(string connectionString, string keyword)
    {
        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        string sql = @"
            SELECT m.title, m.genres, m.objId
            FROM movies2 m
            JOIN objects o ON m.objId = o.objId
            WHERE o.keyword = $1
            LIMIT 1";

        await using var cmd = new NpgsqlCommand(sql, connection);
        cmd.Parameters.AddWithValue(keyword);

        using var reader = await cmd.ExecuteReaderAsync();
        if (await reader.ReadAsync())
        {
            return new MovieExactMatch
            {
                Title = reader.GetString(0),
                Genres = reader.GetString(1),
                ObjId = reader.GetInt32(2)
            };
        }

        return null;
    }

    static async Task<(List<HybridSearchResult>, List<GenreMatch>)> HybridWeightedSearch(string connectionString, float[] queryVector, int limit = 5, string originalQuery = "")
    {
        var results = new List<HybridSearchResult>();
        var genres = new List<GenreMatch>();

        await using var connection = new NpgsqlConnection(connectionString);
        await connection.OpenAsync();

        string genreSql = @"
            SELECT name, description, 1 - (embedding <=> $1::vector) AS similarity
            FROM genresDetails
            WHERE embedding IS NOT NULL
            ORDER BY embedding <=> $1::vector
            LIMIT $2";

        await using var genreCmd = new NpgsqlCommand(genreSql, connection);
        genreCmd.Parameters.AddWithValue(queryVector);
        genreCmd.Parameters.AddWithValue(3);

        using var genreReader = await genreCmd.ExecuteReaderAsync();
        while (await genreReader.ReadAsync())
        {
            genres.Add(new GenreMatch
            {
                Name = genreReader.GetString(0),
                Description = genreReader.GetString(1),
                Similarity = genreReader.GetDouble(2)
            });
        }
        await genreReader.CloseAsync();

        if (genres.Count == 0)
        {
            return (results, genres);
        }

        var queryLower = originalQuery.ToLower();
        var detectedGenre = genres.FirstOrDefault(g => queryLower.Contains(g.Name.ToLower()));

        string genreFilter = "";
        double movieWeight = 0.7;
        double genreWeight = 0.3;

        if (detectedGenre != null)
        {
            genreFilter = $"AND genres ILIKE '%{detectedGenre.Name}%'";
            movieWeight = 0.4;
            genreWeight = 0.6;
            Console.WriteLine($"   🎯 Wykryto gatunek '{detectedGenre.Name}' – filtruję i zwiększam wagę gatunku do 60%");
        }

        string hybridSql = $@"
            WITH movie_similarity AS (
                SELECT 
                    id, 
                    title, 
                    overview, 
                    genres, 
                    1 - (embedding <=> $1::vector) AS movie_sim
                FROM movies2
                WHERE 1=1 {genreFilter}
            ),
            genre_similarity AS (
                SELECT 
                    name,
                    1 - (embedding <=> $1::vector) AS genre_sim
                FROM genresDetails
                WHERE name = ANY($2::text[])
            )
            SELECT 
                m.title,
                m.overview,
                m.genres,
                (($3::float) * m.movie_sim + ($4::float) * COALESCE(g.genre_sim, 0)) AS weighted_score
            FROM movie_similarity m
            LEFT JOIN genre_similarity g ON g.name = ANY(string_to_array(m.genres, ','))
            ORDER BY weighted_score DESC
            LIMIT $5";

        await using var hybridCmd = new NpgsqlCommand(hybridSql, connection);
        hybridCmd.Parameters.AddWithValue(queryVector);
        hybridCmd.Parameters.AddWithValue(genres.Select(g => g.Name).ToArray());
        hybridCmd.Parameters.AddWithValue(movieWeight);
        hybridCmd.Parameters.AddWithValue(genreWeight);
        hybridCmd.Parameters.AddWithValue(limit);

        using var reader = await hybridCmd.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            results.Add(new HybridSearchResult
            {
                Title = reader.GetString(0),
                Overview = reader.GetString(1),
                Genres = reader.GetString(2),
                WeightedScore = reader.GetDouble(3)
            });
        }

        return (results, genres);
    }
}

// ========== KLASY POMOCNICZE ==========

public class Movie
{
    public string Title { get; set; } = string.Empty;
    public string Overview { get; set; } = string.Empty;
    public string Genres { get; set; } = string.Empty;
    public int ObjId { get; set; }
}

public class ObjectItem
{
    public int ObjId { get; set; }
    public string Keyword { get; set; } = string.Empty;
}

public class MovieExactMatch
{
    public string Title { get; set; } = string.Empty;
    public string Genres { get; set; } = string.Empty;
    public int ObjId { get; set; }
}

public class GenreDetail
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
}

public class GenreMatch
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public double Similarity { get; set; }
}

public class HybridSearchResult
{
    public string Title { get; set; } = string.Empty;
    public string Overview { get; set; } = string.Empty;
    public string Genres { get; set; } = string.Empty;
    public double WeightedScore { get; set; }
}