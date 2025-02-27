# Parametry połączenia
$serverName = "localhost"
$databaseName = "TestDB"
$procedureName = "GetUsers"

# Wykonaj procedurę
$query = "EXEC $procedureName"
$result = Invoke-SqlCmd -ServerInstance $serverName -Database $databaseName -Query $query

# Przekształć wynik w kolekcję wierszy
$rows = $result | ForEach-Object {
    [PSCustomObject]@{
        ID   = $_.ID
        Name = $_.Name
        Age  = $_.Age
    }
}

# Wyświetl wynik
$rows