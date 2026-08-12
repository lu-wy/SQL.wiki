using System;
using System.Data;
using System.Data.SqlClient;

public class DatabaseHelper
{
    private readonly string _connectionString;

    public DatabaseHelper(string connectionString)
    {
        _connectionString = connectionString;
    }

    /// <summary>
    /// Wykonuje procedurę składowaną z przekazanym DataTable jako parametrem.
    /// </summary>
    /// <param name="dataTable">DataTable z danymi do przekazania</param>
    /// <param name="storedProcedureName">Nazwa procedury składowanej</param>
    /// <param name="parameterName">Nazwa parametru w procedurze (domyślnie '@dataTable')</param>
    public void ExecuteStoredProcedureWithDataTable(
        DataTable dataTable, 
        string storedProcedureName, 
        string parameterName = "@dataTable")
    {
        if (dataTable == null)
            throw new ArgumentNullException(nameof(dataTable), "DataTable nie może być null.");

        if (string.IsNullOrWhiteSpace(storedProcedureName))
            throw new ArgumentException("Nazwa procedury nie może być pusta.", nameof(storedProcedureName));

        using (var connection = new SqlConnection(_connectionString))
        {
            connection.Open();
            
            // Rozpoczęcie transakcji
            using (var transaction = connection.BeginTransaction())
            {
                try
                {
                    using (var command = new SqlCommand(storedProcedureName, connection, transaction))
                    {
                        command.CommandType = CommandType.StoredProcedure;

                        // Dodanie parametru z DataTable
                        var parameter = command.Parameters.AddWithValue(parameterName, dataTable);
                        parameter.SqlDbType = SqlDbType.Structured; // WAŻNE: dla TVP (Table-Valued Parameter)

                        // Wykonanie procedury (nic nie zwraca)
                        command.ExecuteNonQuery();
                    }

                    // Zatwierdzenie transakcji
                    transaction.Commit();
                }
                catch (Exception ex)
                {
                    // Wycofanie transakcji w razie błędu
                    try
                    {
                        transaction.Rollback();
                    }
                    catch (Exception rollbackEx)
                    {
                        // Logowanie błędu rollback (opcjonalnie)
                        Console.WriteLine($"Błąd podczas rollback: {rollbackEx.Message}");
                    }

                    // Rzucenie wyjątku dalej z oryginalnym błędem
                    throw new Exception($"Błąd podczas wykonywania procedury '{storedProcedureName}': {ex.Message}", ex);
                }
            }
        }
    }
}