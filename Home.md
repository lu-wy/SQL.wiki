$tables = (sqlcmd -S your_server -d your_database -Q "SELECT TABLE_SCHEMA + '.' + TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA LIKE '%Jira%'" -h -1 -W) -split "`n" | Where-Object { $_ -ne "" }

# Wypisz znalezione tabele (do weryfikacji)
Write-Host "Znalezione tabele:"
$tables | ForEach-Object { Write-Host "- $_" }