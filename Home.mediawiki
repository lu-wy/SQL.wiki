using System;
using System.Collections.Generic;
using System.Reflection;
using Microsoft.AnalysisServices.AdomdClient;

public static class DaxQueryExecutor
{
    public static List<T> ExecuteDaxQuery<T>(
        string connectionString,
        string daxQuery,
        Dictionary<string, string>? columnMappings = null,
        Func<AdomdDataReader, T>? customMapper = null
    ) where T : new()
    {
        var results = new List<T>();

        using var connection = new AdomdConnection(connectionString);
        connection.Open();
        using var command = new AdomdCommand(daxQuery, connection);
        using var reader = command.ExecuteReader();

        // 🔸 Jeśli użytkownik podał własny mapper — używamy go
        if (customMapper != null)
        {
            while (reader.Read())
                results.Add(customMapper(reader));

            return results;
        }

        // 🔸 W przeciwnym wypadku — używamy refleksji i (opcjonalnie) columnMappings
        var properties = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance);

        while (reader.Read())
        {
            T item = new T();

            foreach (var prop in properties)
            {
                // Ustal nazwę kolumny (z mapowania lub z nazwy właściwości)
                string columnName = prop.Name;
                if (columnMappings != null && columnMappings.ContainsKey(prop.Name))
                    columnName = columnMappings[prop.Name];

                for (int i = 0; i < reader.FieldCount; i++)
                {
                    if (string.Equals(reader.GetName(i), columnName, StringComparison.OrdinalIgnoreCase))
                    {
                        object value = reader.IsDBNull(i) ? null : reader.GetValue(i);
                        if (value != null && prop.CanWrite)
                        {
                            var targetType = Nullable.GetUnderlyingType(prop.PropertyType) ?? prop.PropertyType;
                            try
                            {
                                prop.SetValue(item, Convert.ChangeType(value, targetType));
                            }
                            catch
                            {
                                // Pomijamy błędy konwersji
                            }
                        }
                        break;
                    }
                }
            }

            results.Add(item);
        }

        return results;
    }
}
