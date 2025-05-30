eq(variables['DEPLOY_TARGET'], '') or eq(variables['DEPLOY_TARGET'], 'StageName')


$baseUrl = "https://azdevops.xyz.pl/katalog1"
$projectName = "MojProjekt"
$releaseDefinitionId = 123
$patToken = "twój-token-PAT"
$targetStage = "Production"  # Tylko ten stage się uruchomi

# Autoryzacja
$headers = @{
    Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$patToken"))
    "Content-Type" = "application/json"
}

# Żądanie tworzące release z zmienną DEPLOY_TARGET
$body = @{
    definitionId = $releaseDefinitionId
    variables = @{
        DEPLOY_TARGET = @{ value = "$targetStage"; isSecret = $false }
    }
} | ConvertTo-Json -Depth 5

$apiUrl = "$baseUrl/$projectName/_apis/release/releases?api-version=6.0"
$response = Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body

Write-Host "🚀 Release utworzony! Tylko stage '$targetStage' zostanie wykonany."
Write-Host "🔗 Link: $($response._links.web.href)"