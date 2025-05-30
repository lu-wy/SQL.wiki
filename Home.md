# --- Dane do zmiany ---
$orgName = "TwojaOrganizacja"
$projectName = "TwojProjekt"
$releaseDefinitionId = 123   # ID definicji Release (szablonu)
$environmentId = 123         # Environment ID (Stage)
$pat = "twoj_pat_token"     # PAT z uprawnieniami (Release: Read & Execute)

# --- Autoryzacja ---
$base64AuthInfo = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
$headers = @{ Authorization = "Basic $base64AuthInfo"; "Content-Type" = "application/json" }

# --- Pobierz najnowszy Release ID ---
$releasesUrl = "https://vsrm.dev.azure.com/$orgName/$projectName/_apis/release/releases?definitionId=$releaseDefinitionId&`$top=1&api-version=7.1-preview.1"
$latestRelease = Invoke-RestMethod -Uri $releasesUrl -Headers $headers -Method Get
$releaseId = $latestRelease.value[0].id

# --- Wyzwól Stage ---
$body = @{ status = "inProgress"; comment = "Triggered via PowerShell" } | ConvertTo-Json
$triggerUrl = "https://vsrm.dev.azure.com/$orgName/$projectName/_apis/release/releases/$releaseId/environments/$environmentId?api-version=7.1-preview.1"
$response = Invoke-RestMethod -Uri $triggerUrl -Headers $headers -Method Patch -Body $body

Write-Host "🚀 Uruchomiono Stage (Environment ID: $environmentId) w Release ID $releaseId"