# Konfiguracja
$baseUrl = "https://azdevops.xyz.pl/katalog1"
$projectName = "MojProjekt"
$releaseDefinitionId = 123  # Zastąp prawdziwym ID Release Definition
$patToken = "twój-token-PAT"  # PAT z uprawnieniami "Release (Read & execute)"

# URL API
$apiUrl = "$baseUrl/$projectName/_apis/release/releases?api-version=6.0"

# Autoryzacja
$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$patToken"))
$headers = @{
    Authorization = "Basic $base64Auth"
    "Content-Type" = "application/json"
}

# Minimalne ciało żądania (użyje najnowszego artefaktu)
$body = @{
    definitionId = $releaseDefinitionId
    description = "Release wyzwolony z PowerShell (najnowszy artefakt)"
} | ConvertTo-Json -Depth 3

# Wywołanie API
try {
    $response = Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body
    Write-Host "✅ Release uruchomiony pomyślnie z najnowszym artefaktem!"
    Write-Host "🆔 ID Release: $($response.id)"
    Write-Host "🔗 Link: $($response._links.web.href)"
}
catch {
    Write-Host "❌ Błąd: $($_.Exception.Message)" -ForegroundColor Red
    if ($_.ErrorDetails.Message) {
        Write-Host "Szczegóły: $($_.ErrorDetails.Message)" -ForegroundColor Yellow
    }
}