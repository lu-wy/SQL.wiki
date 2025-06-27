// Pobierz wszystkie kolumny w readerze
for (int i = 0; i < reader.FieldCount; i++)
{
    Console.WriteLine($"{i}: {reader.GetName(i)}");
}

// Teraz czytaj dane
while (reader.Read())
{
    string columnName = reader["Name"] != DBNull.Value ? reader["Name"].ToString() :
                         reader["ObjectName"] != DBNull.Value ? reader["ObjectName"].ToString() :
                         reader["Caption"] != DBNull.Value ? reader["Caption"].ToString() :
                         "Unknown";

    Console.WriteLine($"Column: {columnName}");
}
