public List<List<object>> Query(string sql, string connStr)
{
    var result = new List<List<object>>();

    using var conn = new SqlConnection(connStr);
    using var cmd = new SqlCommand(sql, conn);
    conn.Open();

    using var reader = cmd.ExecuteReader();
    while (reader.Read())
    {
        var row = new List<object>(reader.FieldCount);
        for (int i = 0; i < reader.FieldCount; i++)
        {
            row.Add(reader.IsDBNull(i) ? null : reader.GetValue(i));
        }
        result.Add(row);
    }
    return result;
}