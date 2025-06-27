using System;
using System.Data;
using System.Data.OleDb;

class Program
{
    static void Main()
    {
        string connString = 
            "Provider=MSOLAP;" +
            "Data Source=localhost;" +  // lub serwer SSAS
            "Initial Catalog=ModelName;"; // nazwa modelu tabular

        using (var conn = new OleDbConnection(connString))
        {
            conn.Open();

            string query = "SELECT * FROM $SYSTEM.TMSCHEMA_TABLES";

            using (var cmd = new OleDbCommand(query, conn))
            using (var reader = cmd.ExecuteReader())
            {
                while (reader.Read())
                {
                    Console.WriteLine($"Table: {reader["Name"]}");
                }
            }
        }
    }
}
