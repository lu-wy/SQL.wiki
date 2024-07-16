# Logowanie komendy
"Running command: $command" | Out-File -FilePath "C:\path\to\working\directory\log.txt" -Append

# Uruchomienie komendy
Invoke-Expression $command

# Logowanie po zakończeniu komendy
"End of script execution" | Out-File -FilePath "C:\path\to\working\directory\log.txt" -Append