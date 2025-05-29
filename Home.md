# Parametry konfiguracyjne
$orgName = "TwojaOrganizacja"
$projectName = "TwojProjekt"
$patToken = "TwojPATToken"
$pipelineId = 123

# Nagłówki autoryzacyjne
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$patToken"))
$headers = @{
    Authorization = "Basic $base64AuthInfo"
    "Content-Type" = "application/json"
}

# URL do API
$url = "https://dev.azure.com/$orgName/$projectName/_apis/pipelines/$pipelineId/runs?api-version=6.0-preview.1"

# Minimalne dane do uruchomienia pipeline
$body = @{
    resources = @{
        repositories = @{
            self = @{
                refName = "refs/heads/main"
            }
        }
    }
} | ConvertTo-Json -Depth 10

try {
    Write-Host "Uruchamianie pipeline $pipelineId..."
    $response = Invoke-RestMethod -Uri $url -Method Post -Headers $headers -Body $body
    
    Write-Host "Pipeline uruchomiony pomyślnie!"
    Write-Host "ID uruchomienia: $($response.id)"
    Write-Host "Link: $($response._links.web.href)"
}
catch {
    Write-Host "Błąd:" -ForegroundColor Red
    Write-Host "Status: $($_.Exception.Response.StatusCode.value__)"
    Write-Host "Message: $($_.ErrorDetails.Message)"
}