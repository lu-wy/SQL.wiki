using System;
using System.Data;
using System.Data.OleDb;

class Program
{
    static void Main()
    {
        string connString = "Provider=MSOLAP;Data Source=localhost;Initial Catalog=TwojModel;";
        string daxQuery = @"
EVALUATE
SUMMARIZECOLUMNS(
    'Sales'[Product],
    'Sales'[Date],
    ""Total Sales"", [Total Sales],
    ""Units Sold"", [Units Sold]
)";

        using (var conn = new OleDbConnection(connString))
        {
            conn.Open();

            using (var cmd = new OleDbCommand(daxQuery, conn))
            using (var reader = cmd.ExecuteReader())
            {
                // Pobieranie nagłówków kolumn
                for (int i = 0; i < reader.FieldCount; i++)
                {
                    Console.Write(reader.GetName(i) + "\t");
                }
                Console.WriteLine();

                // Pobieranie danych
                while (reader.Read())
                {
                    for (int i = 0; i < reader.FieldCount; i++)
                    {
                        Console.Write(reader[i] + "\t");
                    }
                    Console.WriteLine();
                }
            }
        }
    }
}
