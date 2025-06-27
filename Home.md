using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;

class Program
{
    static void Main()
    {
        string connString = "Provider=MSOLAP;Data Source=localhost;";
        using (var conn = new OleDbConnection(connString))
        {
            conn.Open();

            // === Pobierz modele (bazy) ===
            var databases = new List<string>();
            using (var cmd = new OleDbCommand("SELECT * FROM $SYSTEM.DBSCHEMA_CATALOGS", conn))
            using (var reader = cmd.ExecuteReader())
            {
                Console.WriteLine("=== MODELE ===");
                while (reader.Read())
                {
                    string dbName = reader["CATALOG_NAME"].ToString();
                    databases.Add(dbName);
                    Console.WriteLine($"Model: {dbName}");
                }
            }

            foreach (var db in databases)
            {
                Console.WriteLine($"\n====================\nModel: {db}\n====================");

                // Połącz się do konkretnego modelu
                string modelConnString = $"Provider=MSOLAP;Data Source=localhost;Initial Catalog={db};";
                using (var modelConn = new OleDbConnection(modelConnString))
                {
                    modelConn.Open();

                    // === Pobierz tabele ===
                    var tableMap = new Dictionary<int, string>();
                    using (var cmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_TABLES", modelConn))
                    using (var reader = cmd.ExecuteReader())
                    {
                        Console.WriteLine("\n--- Tabele ---");
                        while (reader.Read())
                        {
                            int id = Convert.ToInt32(reader["ID"]);
                            string name = reader["Name"].ToString();
                            tableMap[id] = name;
                            Console.WriteLine($"Tabela: {name} (ID: {id})");
                        }
                    }

                    // === Pobierz kolumny ===
                    using (var cmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", modelConn))
                    using (var reader = cmd.ExecuteReader())
                    {
                        Console.WriteLine("\n--- Kolumny ---");
                        while (reader.Read())
                        {
                            int tableId = Convert.ToInt32(reader["TableID"]);
                            string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
                            string columnName = reader["Name"]?.ToString() ?? reader["ExplicitName"]?.ToString() ?? "(Brak nazwy)";
                            Console.WriteLine($"Kolumna: {columnName} w tabeli: {tableName}");
                        }
                    }

                    // === Pobierz miary ===
                    using (var cmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_MEASURES", modelConn))
                    using (var reader = cmd.ExecuteReader())
                    {
                        Console.WriteLine("\n--- Miary ---");
                        while (reader.Read())
                        {
                            int tableId = Convert.ToInt32(reader["TableID"]);
                            string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
                            string measureName = reader["Name"].ToString();
                            Console.WriteLine($"Miara: {measureName} w tabeli: {tableName}");
                        }
                    }
                }
            }
        }
    }
}
