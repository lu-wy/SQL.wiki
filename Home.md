using (var conn = new OleDbConnection(connString))
{
    conn.Open();

    string query = "SELECT * FROM $SYSTEM.DBSCHEMA_CATALOGS";

    using (var cmd = new OleDbCommand(query, conn))
    using (var reader = cmd.ExecuteReader())
    {
        while (reader.Read())
        {
            Console.WriteLine($"Model (Database): {reader["CATALOG_NAME"]}");
        }
    }
}
