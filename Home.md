# Parametry połączenia
$serverName = "abc.database.windows.net"  # Nazwa serwera SQL
$databaseName = "def"  # Nazwa bazy danych
$query = "SELECT TOP 10 * FROM your_table_name"  # Zapytanie SQL

# Ustawienie stringa połączenia, wymuszenie SSL
$connectionString = "Server=$serverName;Database=$databaseName;Integrated Security=True;Encrypt=True;TrustServerCertificate=False;"

# Tworzenie połączenia
$connection = New-Object System.Data.SqlClient.SqlConnection
$connection.ConnectionString = $connectionString

# Otwieranie połączenia
$connection.Open()

# Tworzenie komendy SQL
$command = $connection.CreateCommand()
$command.CommandText = $query

# Wykonanie zapytania i wyświetlenie wyników
$reader = $command.ExecuteReader()

while ($reader.Read()) {
    Write-Output $reader[0]  # Przykład wyświetlenia pierwszej kolumny
}

# Zamknięcie połączenia
$connection.Close()
