Console.WriteLine("\n=== ATRYBUTY (widoczne kolumny) ===");

using (var cmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", conn))
using (var reader = cmd.ExecuteReader())
{
    while (reader.Read())
    {
        bool isHidden = reader["IsHidden"] != DBNull.Value && Convert.ToBoolean(reader["IsHidden"]);
        if (!isHidden) // tylko widoczne kolumny
        {
            int tableId = Convert.ToInt32(reader["TableID"]);
            string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";
            string columnName = reader["Name"].ToString();
            string dataType = reader["DataType"].ToString();

            Console.WriteLine($"Atrybut: {columnName} w tabeli: {tableName} (Typ: {dataType})");
        }
    }
}
