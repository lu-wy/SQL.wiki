# Parametry połączenia
$serverName = "nazwa_serwera"
$databaseName = "nazwa_bazy"
$procedureName = "nazwa_procedury"

# Utwórz połączenie z bazą danych
$connectionString = "Server=$serverName;Database=$databaseName;Integrated Security=True;"
$connection = New-Object System.Data.SqlClient.SqlConnection
$connection.ConnectionString = $connectionString
$connection.Open()

# Funkcja do wykonania zapytania i zwrócenia wyniku
function ExecuteQuery($query) {
    $command = $connection.CreateCommand()
    $command.CommandText = $query
    $reader = $command.ExecuteReader()  # Używamy ExecuteReader zamiast ExecuteScalar

    # Przekształć wynik w kolekcję wierszy
    $rows = @()
    while ($reader.Read()) {
        $row = [PSCustomObject]@{
            Kolumna1 = $reader["Kolumna1"]
            Kolumna2 = $reader["Kolumna2"]
            Kolumna3 = $reader["Kolumna3"]
            # Dodaj więcej kolumn, jeśli są potrzebne
        }
        $rows += $row
    }

    $reader.Close()
    return $rows
}

# Wykonaj procedurę składowaną
$query = "EXEC $procedureName"
$rows = ExecuteQuery $query

# Zamknij połączenie
$connection.Close()

# Wyświetl wynik
$rows