$organization = "TwojaOrganizacja"
$project = "TwojProjekt"
$releaseDefinitionId = 17
$stageName = "ABC"  # Nazwa stage'u, który chcesz uruchomić
$pat = "TwojPersonalAccessToken"

$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$($pat)"))

# Pobierz najnowszy release
$uri = "https://vsrm.dev.azure.com/$organization/$project/_apis/release/releases?definitionId=$releaseDefinitionId&`$top=1&api-version=6.0"
$response = Invoke-RestMethod -Uri $uri -Method Get -Headers @{Authorization = "Basic $base64AuthInfo"}
$latestReleaseId = $response.value[0].id

# Pobierz szczegóły release'u aby znaleźć ID środowiska
$uri = "https://vsrm.dev.azure.com/$organization/$project/_apis/release/releases/$latestReleaseId?api-version=6.0"
$releaseDetails = Invoke-RestMethod -Uri $uri -Method Get -Headers @{Authorization = "Basic $base64AuthInfo"}

# Znajdź ID środowiska dla stage'u "ABC"
$stageId = ($releaseDetails.environments | Where-Object { $_.name -eq $stageName }).id

if ($stageId) {
    $uri = "https://vsrm.dev.azure.com/$organization/$project/_apis/release/releases/$latestReleaseId/environments/$stageId?api-version=6.0"
    
    $body = @{
        status = "inProgress"
    } | ConvertTo-Json
    
    try {
        $result = Invoke-RestMethod -Uri $uri -Method Patch -Headers @{
            Authorization = "Basic $base64AuthInfo"
            "Content-Type" = "application/json"
        } -Body $body
        
        Write-Host "Rozpoczęto deployment stage'u '$stageName' (ID: $stageId) w releasie $latestReleaseId"
        Write-Host "Status: $($result.status)"
    } catch {
        Write-Host "Błąd podczas uruchamiania stage'u: $_"
    }
} else {
    Write-Host "Nie znaleziono stage'u o nazwie '$stageName' w releasie $latestReleaseId"
}