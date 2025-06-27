using System;
using System.Data;

class Program
{
    static void Main()
    {
        string connString = "Provider=MSOLAP;Data Source=localhost;Initial Catalog=ModelName;";
        using (var conn = new System.Data.OleDb.OleDbConnection(connString))
        {
            conn.Open();
            DataTable databases = conn.GetSchema("DBSCHEMA_CATALOGS");
            foreach (DataRow row in databases.Rows)
            {
                Console.WriteLine("Model (Database): " + row["CATALOG_NAME"]);
            }
        }
    }
}
