https://www.otomoto.pl/osobowe/seg-minivan--seg-suv/od-2015?search%5Bfilter_enum_country_origin%5D=pl&search%5Bfilter_enum_damaged%5D=0&search%5Bfilter_enum_fuel_type%5D%5B0%5D=petrol&search%5Bfilter_enum_fuel_type%5D%5B1%5D=hybrid&search%5Bfilter_enum_fuel_type%5D%5B2%5D=plugin-hybrid&search%5Bfilter_enum_gearbox%5D=manual&search%5Bfilter_enum_no_accident%5D=1&search%5Bfilter_enum_registered%5D=1&search%5Bfilter_float_engine_capacity%3Afrom%5D=1250&search%5Bfilter_float_mileage%3Ato%5D=170000&search%5Bfilter_float_price%3Ato%5D=65000&search%5Border%5D=filter_float_price%3Aasc&search%5Badvanced_search_expanded%5D=true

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