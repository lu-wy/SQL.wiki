using System;
using System.Collections.Generic;
using System.Data.OleDb;

class Program
{
    static void Main()
    {
        string connString = "Provider=MSOLAP;Data Source=localhost;Initial Catalog=ModelName;";
        
        using (var conn = new OleDbConnection(connString))
        {
            conn.Open();

            Console.WriteLine("=== MODELE (BAZY DANYCH) ===");
            using (var dbCmd = new OleDbCommand("SELECT * FROM $SYSTEM.DBSCHEMA_CATALOGS", conn))
            using (var dbReader = dbCmd.ExecuteReader())
            {
                while (dbReader.Read())
                {
                    Console.WriteLine($"Model: {dbReader["CATALOG_NAME"]}");
                }
            }

            // Pobierz mapę TableID -> TableName
            var tableMap = new Dictionary<int, string>();
            Console.WriteLine("\n=== TABELLE ===");
            using (var tableCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_TABLES", conn))
            using (var tableReader = tableCmd.ExecuteReader())
            {
                while (tableReader.Read())
                {
                    int id = Convert.ToInt32(tableReader["ID"]);
                    string name = tableReader["Name"].ToString();
                    tableMap[id] = name;
                    Console.WriteLine($"Table: {name} (ID: {id})");
                }
            }

            // Kolumny
            Console.WriteLine("\n=== KOLUMNY ===");
            using (var colCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", conn))
            using (var colReader = colCmd.ExecuteReader())
            {
                while (colReader.Read())
                {
                    int tableId = Convert.ToInt32(colReader["TableID"]);
                    string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
                    Console.WriteLine($"Column: {colReader["Name"]} in Table: {tableName}");
                }
            }

            // Miary
            Console.WriteLine("\n=== MIARY ===");
            using (var measureCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_MEASURES", conn))
            using (var measureReader = measureCmd.ExecuteReader())
            {
                while (measureReader.Read())
                {
                    int tableId = Convert.ToInt32(measureReader["TableID"]);
                    string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
                    Console.WriteLine($"Measure: {measureReader["Name"]} in Table: {tableName}");
                }
            }

            // KPI
            Console.WriteLine("\n=== KPI ===");
            using (var kpiCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_KPIS", conn))
            using (var kpiReader = kpiCmd.ExecuteReader())
            {
                while (kpiReader.Read())
                {
                    int tableId = Convert.ToInt32(kpiReader["TableID"]);
                    string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
                    Console.WriteLine($"KPI: {kpiReader["Name"]} in Table: {tableName}");
                }
            }

            // Relacje
            Console.WriteLine("\n=== RELACJE ===");
            using (var relCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_RELATIONSHIPS", conn))
            using (var relReader = relCmd.ExecuteReader())
            {
                while (relReader.Read())
                {
                    int fromId = Convert.ToInt32(relReader["FromTableID"]);
                    int toId = Convert.ToInt32(relReader["ToTableID"]);

                    string fromTable = tableMap.ContainsKey(fromId) ? tableMap[fromId] : "Unknown";
                    string toTable = tableMap.ContainsKey(toId) ? tableMap[toId] : "Unknown";

                    Console.WriteLine($"Relationship: {fromTable} → {toTable}");
                }
            }
        }
    }
}
