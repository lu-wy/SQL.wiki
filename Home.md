# Ustawienie URL API i nagłówków
$apiUrl = "https://twojserwer/api/yourcontroller/youraction/$(YourParam)"
$headers = @{
    "Authorization" = "Bearer $(MyAuthToken)"  # Jeśli używasz tokena Bearer do autoryzacji
    "Content-Type"  = "application/json"
}

# Wywołanie REST API za pomocą Invoke-RestMethod
$response = Invoke-RestMethod -Uri $apiUrl -Headers $headers -Method Get

# Wyświetlanie odpowiedzi
Write-Host "Response: $($response)"

# Opcjonalnie możesz również sprawdzić status HTTP odpowiedzi
if ($response.StatusCode -eq 200) {
    Write-Host "API wywołane pomyślnie"
} else {
    Write-Host "Błąd wywołania API: $($response.StatusCode)"
}
