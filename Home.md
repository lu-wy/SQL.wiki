using Microsoft.AnalysisServices;
using System;
using System.Collections.Generic;
using System.Linq;

public class AnalysisServicesHelper
{
    private readonly string _serverName;

    public AnalysisServicesHelper(string serverName)
    {
        _serverName = serverName;
    }

    // Metoda do testowania połączenia
    public bool TestConnection()
    {
        try
        {
            using (var server = new Server())
            {
                server.Connect(_serverName);
                return server.Connected;
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd połączenia: {ex.Message}");
            return false;
        }
    }
}


public List<ModelInfo> GetAvailableModels()
{
    var models = new List<ModelInfo>();

    using (var server = new Server())
    {
        try
        {
            // Nawiązanie połączenia
            server.Connect(_serverName);

            // Pobranie wszystkich baz danych (modeli)
            foreach (Database db in server.Databases)
            {
                // Pomijamy systemowe bazy danych
                if (db.Name.StartsWith("$")) continue;

                models.Add(new ModelInfo
                {
                    Name = db.Name,
                    CreatedTimestamp = db.CreatedTimestamp,
                    LastUpdate = db.LastUpdate,
                    SizeInMB = db.EstimatedSize / (1024 * 1024),
                    CompatibilityLevel = db.CompatibilityLevel
                });
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd podczas pobierania modeli: {ex.Message}");
        }
        finally
        {
            if (server.Connected)
                server.Disconnect();
        }
    }

    return models.OrderBy(m => m.Name).ToList();
}

public class ModelInfo
{
    public string Name { get; set; }
    public DateTime CreatedTimestamp { get; set; }
    public DateTime LastUpdate { get; set; }
    public double SizeInMB { get; set; }
    public int CompatibilityLevel { get; set; }
}