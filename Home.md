# Ustawienia połączenia
$server = "TwojaInstancjaSQL"
$connectionString = "Server=$server;Database=msdb;Integrated Security=True;"
$connection = New-Object System.Data.SqlClient.SqlConnection
$connection.ConnectionString = $connectionString

# Pierwsze zapytanie (procedura, która zwraca 0 lub 1)
$query = "EXEC YourStoredProcedure"  # Zamień na swoje zapytanie

# Drugie zapytanie, które ma zostać uruchomione, gdy wynik to 0
$query2 = "EXEC AnotherStoredProcedure"  # Zamień na swoje zapytanie

# Funkcja do wykonania zapytania i sprawdzenia wyniku
function ExecuteQuery($query) {
    $command = $connection.CreateCommand()
    $command.CommandText = $query
    $reader = $command.ExecuteReader()

    if ($reader.Read()) {
        return $reader[0]  # Zwraca pierwszy wynik zapytania (0 lub 1)
    }
    return $null
}

# Otwórz połączenie
$connection.Open()

# Wykonaj pierwsze zapytanie
$result = ExecuteQuery($query)

if ($result -eq 0) {
    # Jeśli wynik to 0, uruchom query2
    Write-Host "Wynik to 0, uruchamiam drugie zapytanie..."
    $command.CommandText = $query2
    $command.ExecuteNonQuery()
} elseif ($result -eq 1) {
    # Jeśli wynik to 1, nasłuchuj co 15 sekund
    Write-Host "Wynik to 1, czekam na 0..."
    while ($result -eq 1) {
        Start-Sleep -Seconds 15
        $result = ExecuteQuery($query)  # Sprawdź ponownie wynik
        Write-Host "Ponowne sprawdzenie... Wynik: $result"
    }

    # Gdy wynik zmieni się na 0, uruchom query2
    Write-Host "Wynik to 0, uruchamiam drugie zapytanie..."
    $command.CommandText = $query2
    $command.ExecuteNonQuery()
}

# Zamknij połączenie
$connection.Close()
