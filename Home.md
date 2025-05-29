# Konfiguracja
$baseUrl = "https://azdevops.xyz.pl/katalog1"
$projectName = "MojProjekt"
$releaseDefinitionId = 123
$patToken = "twój-token-PAT"
$targetStageName = "Production"  # 👈 Nazwa stage'a, który chcesz uruchomić

# URL API
$apiUrl = "$baseUrl/$projectName/_apis/release/releases?api-version=6.0"

# Autoryzacja
$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$patToken"))
$headers = @{
    Authorization = "Basic $base64Auth"
    "Content-Type" = "application/json"
}

# Body z wyborem stage'a
$body = @{
    definitionId = $releaseDefinitionId
    isDraft = $false
    description = "Uruchomienie tylko stage'a: $targetStageName"
    properties = @{
        "ReleaseProperties.SpecificStageIdentifier" = $targetStageName  # 👈 Kluczowy parametr
    }
} | ConvertTo-Json -Depth 5

# Wywołanie API
try {
    $response = Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body
    Write-Host "✅ Uruchomiono Release (stage: $targetStageName)!"
    Write-Host "🔹 ID Release: $($response.id)"
    Write-Host "🔗 Link: $($response._links.web.href)"
}
catch {
    Write-Host "❌ Błąd: $($_.Exception.Message)" -ForegroundColor Red
    if ($_.ErrorDetails.Message) {
        Write-Host "Szczegóły: $($_.ErrorDetails.Message)" -ForegroundColor Yellow
    }
}