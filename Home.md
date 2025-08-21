public int UpdateStatusByIds(int status, IEnumerable<int> ids)
{
    using var connection = new SqlConnection(_connectionString);
    connection.Open();
    
    // TRANSACJA - wszystkie operacje albo się powiodą, albo żadna
    using var transaction = connection.BeginTransaction();
    
    try
    {
        var idsTable = new DataTable();
        idsTable.Columns.Add("Id", typeof(int));
        
        foreach (var id in ids)
        {
            idsTable.Rows.Add(id);
        }

        using var command = new SqlCommand("UpdateStatusByIdsTVP", connection, transaction);
        command.CommandType = CommandType.StoredProcedure;
        
        command.Parameters.AddWithValue("@Status", status);
        command.Parameters.Add(new SqlParameter
        {
            ParameterName = "@Ids",
            SqlDbType = SqlDbType.Structured,
            TypeName = "dbo.IntList",
            Value = idsTable
        });

        var outputParam = new SqlParameter
        {
            ParameterName = "@RowsAffected",
            SqlDbType = SqlDbType.Int,
            Direction = ParameterDirection.Output
        };
        command.Parameters.Add(outputParam);

        command.ExecuteNonQuery();
        
        transaction.Commit(); // ZATWIERDZAMY transakcję
        
        return (int)outputParam.Value;
    }
    catch
    {
        transaction.Rollback(); // WYCOFUJEMY w przypadku błędu
        throw;
    }
}