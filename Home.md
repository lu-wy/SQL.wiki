using Npgsql;

public async Task BulkInsertDataAsync(List<Dictionary<string, string>> data, string connectionString)
{
    using var conn = new NpgsqlConnection(connectionString);
    await conn.OpenAsync();

    using var writer = conn.BeginBinaryImport(
        "COPY twoja_tabela (rowid, modelname, tablename, atributtename, expression, description, dictmeasuresource, relatedmeasuresource) FROM STDIN (FORMAT BINARY)"
    );

    foreach (var row in data)
    {
        writer.StartRow();
        writer.Write(row.GetValueOrDefault("rowId"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("modelname"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("tablename"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("atributtename"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("expression"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("description"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("dictmeasuresource"), NpgsqlTypes.NpgsqlDbType.Varchar);
        writer.Write(row.GetValueOrDefault("relatedmeasuresource"), NpgsqlTypes.NpgsqlDbType.Varchar);
    }

    await writer.CompleteAsync();
}