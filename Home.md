try {
    # Otwórz połączenie
    $connection.Open()

    # Twoje operacje na bazie danych
    $query = "EXEC SomeStoredProcedure"
    $command = $connection.CreateCommand()
    $command.CommandText = $query
    $command.ExecuteNonQuery()
}
catch {
    Write-Host "Wystąpił błąd: $_"
}
finally {
    # Upewnij się, że połączenie jest zamknięte
    if ($connection.State -eq 'Open') {
        $connection.Close()
        Write-Host "Połączenie zostało zamknięte."
    }
}
