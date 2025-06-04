# Parametry
$org = "https://dev.azure.com/myorg"
$project = "MyProject"
$releaseId = 1234             # <- ID utworzonego release
$targetStageName = "DeployToQA"  # <- Nazwa stage'a, który chcesz uruchomić
$pat = "<YOUR_PAT_HERE>"      # <- Twój Personal Access Token

# Nagłówki do autoryzacji
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
$headers = @{
    Authorization = "Basic $base64AuthInfo"
    "Content-Type" = "application/json"
}

# Pobierz szczegóły release'u
$releaseUrl = "$org/$project/_apis/release/releases/$releaseId?api-version=7.0"
$release = Invoke-RestMethod -Uri $releaseUrl -Headers $headers -Method Get

# Znajdź ID środowiska (stage'a), który chcesz uruchomić
$envToRun = $release.environments | Where-Object { $_.name -eq $targetStageName }

if ($null -eq $envToRun) {
    Write-Host "❌ Stage '$targetStageName' nie został znaleziony w release ID $releaseId"
    exit 1
}

$envId = $envToRun.id
Write-Host "✅ Znaleziono stage '$targetStageName' (Environment ID: $envId)"

# Wyślij żądanie startujące ten konkretny stage
$startUrl = "$org/$project/_apis/release/releases/$releaseId/environments/$envId?api-version=7.0"
$body = @{
    status = "inProgress"
} | ConvertTo-Json

$response = Invoke-RestMethod -Uri $startUrl -Headers $headers -Method Patch -Body $body

Write-Host "🚀 Stage '$targetStageName' został uruchomiony!"
