 public static async Task BulkInsertAsync<T>(
        IEnumerable<T> items,
        string destinationTable,
        string connectionString)
    {
        if (items == null || !items.Any())
            throw new ArgumentException("Kolekcja jest pusta.", nameof(items));

        if (string.IsNullOrWhiteSpace(destinationTable))
            throw new ArgumentException("Nie podano nazwy tabeli docelowej.", nameof(destinationTable));

        // Walidacja nazwy tabeli (prosta, aby uniknąć SQL injection)
        if (!Regex.IsMatch(destinationTable, @"^[A-Za-z0-9_\[\]]+$"))
            throw new ArgumentException("Nieprawidłowa nazwa tabeli docelowej.");

        // 1. Zamiana kolekcji na DataTable
        DataTable table = ToDataTable(items);

        using (var connection = new SqlConnection(connectionString))
        {
            await connection.OpenAsync();

            using (var transaction = connection.BeginTransaction())
            {
                try
                {
                    using (var bulkCopy = new SqlBulkCopy(connection, SqlBulkCopyOptions.Default, transaction))
                    {
                        bulkCopy.DestinationTableName = destinationTable;

                        // Mapowanie kolumn
                        foreach (DataColumn col in table.Columns)
                            bulkCopy.ColumnMappings.Add(col.ColumnName, col.ColumnName);

                        // Asynchroniczny zapis danych
                        await bulkCopy.WriteToServerAsync(table);
                    }

                    transaction.Commit();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }
            }
        }
    }

    private static DataTable ToDataTable<T>(IEnumerable<T> data)
    {
        var table = new DataTable();
        var props = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance);

        // Tworzenie kolumn na podstawie właściwości
        foreach (var prop in props)
        {
            var propType = Nullable.GetUnderlyingType(prop.PropertyType) ?? prop.PropertyType;
            table.Columns.Add(prop.Name, propType);
        }

        // Wypełnianie wierszy
        foreach (var item in data)
        {
            var values = props.Select(p => p.GetValue(item, null) ?? DBNull.Value).ToArray();
            table.Rows.Add(values);
        }

        return table;
    }
}