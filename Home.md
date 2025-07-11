using Dapper;
using System.Data.SqlClient;

public static class AbcLogger
{
    private static readonly string _connString = "Data Source=...;Initial Catalog=...;Integrated Security=True;";

    public static async Task LogAsync(Abc log)
    {
        using var conn = new SqlConnection(_connString);
        await conn.ExecuteAsync("InsertLog",
            new
            {
                log.Timestamp,
                log.Level,
                log.Message,
                log.Exception
            },
            commandType: System.Data.CommandType.StoredProcedure);
    }

    // Dla wygody:
    public static Task InfoAsync(string message) =>
        LogAsync(new Abc { Level = "INFO", Message = message });

    public static Task ErrorAsync(string message, Exception? ex = null) =>
        LogAsync(new Abc { Level = "ERROR", Message = message, Exception = ex?.ToString() });
}
