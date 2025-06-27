using (var conn = new OleDbConnection(connString))
{
    conn.Open();

    string query = "SELECT * FROM $SYSTEM.TMSCHEMA_MEASURES";

    using (var cmd = new OleDbCommand(query, conn))
    using (var reader = cmd.ExecuteReader())
    {
        while (reader.Read())
        {
            Console.WriteLine($"Measure: {reader["Name"]} in Table: {reader["TableID"]}");
        }
    }
}
