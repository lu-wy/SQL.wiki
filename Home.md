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
    # Używamy ExecuteScalar, aby zwrócić pojedynczą wartość (0 lub 1)
    return $command.ExecuteScalar()
}

# Otwórz połączenie
$connection.Open()

# Wykonaj pierwsze zapytanie
$result = ExecuteQuery($query)

if ($result -eq 0) { 
    # Jeśli wynik to 0, uruchamiam query2
    Write-Host "Wynik to 0, uruchamiam drugie zapytanie..."
    $command = $connection.CreateCommand()
    $command.CommandText = $query2
    $command.ExecuteNonQuery()
} elseif ($result -eq 1) {
    # Jeśli wynik to 1, nasłuchuj co 15 sekund
    Write-Host "Wynik to 1, czekam na 0..."

    # Ustaw limit czasu na 40 minut (2400 sekund)
    $startTime = Get-Date
    $maxWaitTime = 40 * 60  # 40 minut w sekundach

    while ($result -eq 1) {
        # Sprawdzamy, czy upłynął maksymalny czas oczekiwania
        $elapsedTime = (Get-Date) - $startTime
        if ($elapsedTime.TotalSeconds -ge $maxWaitTime) {
            Write-Host "Maksymalny czas oczekiwania przekroczony. Skrypt zakończony niepowodzeniem."
            exit 1  # Zakończ skrypt z kodem błędu
        }

        # Czekamy 15 sekund przed kolejnym sprawdzeniem
        Start-Sleep -Seconds 15
        $result = ExecuteQuery($query)  # Sprawdź ponownie wynik
        Write-Host "Ponowne sprawdzenie... Wynik: $result"
    }

    # Gdy wynik zmieni się na 0, uruchom query2
    Write-Host "Wynik to 0, uruchamiam drugie zapytanie..."
    $command = $connection.CreateCommand()
    $command.CommandText = $query2
    $command.ExecuteNonQuery()
}

# Zamknij połączenie
$connection.Close()
