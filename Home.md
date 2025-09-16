using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;
using System.Linq;
using System.Reflection;
using System.Threading.Tasks;

public class DbHelper
{
    public async Task<int> BulkInsertAsync<T>(
        List<T> xyz,
        string connectionString,
        string procedureName,
        string UDTName,
        IEnumerable<string>? excludedProperties = null)
    {
        if (xyz == null || xyz.Count == 0)
            return 0;

        excludedProperties ??= Enumerable.Empty<string>();
        var excludedSet = new HashSet<string>(
            excludedProperties,
            StringComparer.OrdinalIgnoreCase);

        // 1. Tworzymy DataTable na podstawie typu T
        DataTable table = new DataTable();

        PropertyInfo[] props = typeof(T)
            .GetProperties(BindingFlags.Public | BindingFlags.Instance)
            .Where(p => !excludedSet.Contains(p.Name))
            .ToArray();

        foreach (var prop in props)
        {
            Type propType = Nullable.GetUnderlyingType(prop.PropertyType) ?? prop.PropertyType;
            table.Columns.Add(prop.Name, propType);
        }

        foreach (var item in xyz)
        {
            var values = new object[props.Length];
            for (int i = 0; i < props.Length; i++)
                values[i] = props[i].GetValue(item) ?? DBNull.Value;
            table.Rows.Add(values);
        }

        int rowsInserted = 0;

        using (var conn = new SqlConnection(connectionString))
        {
            await conn.OpenAsync();

            using (var transaction = conn.BeginTransaction())
            using (var cmd = new SqlCommand(procedureName, conn, transaction))
            {
                cmd.CommandType = CommandType.StoredProcedure;

                // 2. Dodajemy parametr typu UDT
                var param = cmd.Parameters.AddWithValue("@data", table);
                param.SqlDbType = SqlDbType.Structured;
                param.TypeName = UDTName;

                try
                {
                    object result = await cmd.ExecuteScalarAsync();
                    rowsInserted = Convert.ToInt32(result);
                    transaction.Commit();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }
            }
        }

        return rowsInserted;
    }
}
