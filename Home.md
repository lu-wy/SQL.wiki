# Parametry połączenia
$serverName = "abc.database.windows.net"   # Nazwa serwera SQL
$databaseName = "def"  # Nazwa bazy danych
$query = "SELECT TOP 10 * FROM your_table_name"  # Zapytanie SQL

# Wykonanie zapytania SQL przy użyciu Windows Authentication
Invoke-Sqlcmd -ServerInstance $serverName -Database $databaseName -Query $query -IntegratedSecurity $true
