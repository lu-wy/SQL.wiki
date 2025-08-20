using System;
using System.Collections.Generic;
using System.Data;
using System.Data.SqlClient;

public class DatabaseService
{
    private readonly string _connectionString;

    public DatabaseService(string connectionString)
    {
        _connectionString = connectionString;
    }

    public int UpdateStatusByIds(int status, IEnumerable<int> ids)
    {
        using (var connection = new SqlConnection(_connectionString))
        {
            connection.Open();
            
            // Tworzymy DataTable dla parametru TVP
            var idsTable = new DataTable();
            idsTable.Columns.Add("Id", typeof(int));
            
            foreach (var id in ids)
            {
                idsTable.Rows.Add(id);
            }

            using (var command = new SqlCommand("UpdateStatusByIdsTVP", connection))
            {
                command.CommandType = CommandType.StoredProcedure;
                
                // Dodajemy parametry
                command.Parameters.AddWithValue("@Status", status);
                command.Parameters.Add(new SqlParameter
                {
                    ParameterName = "@Ids",
                    SqlDbType = SqlDbType.Structured,
                    TypeName = "dbo.IntList", // Nazwa typu w bazie
                    Value = idsTable
                });

                // Wykonujemy procedurę
                var rowsAffected = command.ExecuteNonQuery();
                return rowsAffected;
            }
        }
    }
}