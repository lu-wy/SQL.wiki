// === KOLUMNY ===
Console.WriteLine("\n=== KOLUMNY ===");

using (var colCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", conn))
using (var colReader = colCmd.ExecuteReader())
{
    // Wypisz wszystkie dostępne kolumny (diagnostycznie)
    Console.WriteLine("\nDostępne kolumny w TMSCHEMA_COLUMNS:");
    for (int i = 0; i < colReader.FieldCount; i++)
    {
        Console.WriteLine($" - {colReader.GetName(i)}");
    }
    Console.WriteLine();

    while (colReader.Read())
    {
        string colName = "(Unknown)";
        try
        {
            colName = colReader["Name"]?.ToString()
                   ?? colReader["ColumnName"]?.ToString()
                   ?? "(Unnamed)";
        }
        catch (IndexOutOfRangeException)
        {
            Console.WriteLine("⚠️ Brak kolumny 'Name' ani 'ColumnName'.");
        }

        int tableId = Convert.ToInt32(colReader["TableID"]);
        string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";

        Console.WriteLine($"Column: {colName} in Table: {tableName}");
    }
}
