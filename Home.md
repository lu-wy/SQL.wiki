# --- PARAMETRY (zmień te wartości!) ---
$orgName = "TwojaOrganizacja"
$projectName = "TwojProjekt"
$releaseId = 456              # ID ISTNIEJĄCEGO Release (sprawdź w URL)
$environmentId = 123          # Environment ID (Stage)
$pat = "twoj_pat_z_uprawnieniami_Release"  # PAT z uprawnieniami "Release (Read & Execute)"

# --- AUTORYZACJA ---
$base64Auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
$headers = @{
    Authorization = "Basic $base64Auth"
    "Content-Type" = "application/json"
    "Accept" = "application/json"  # Wymagane przez niektóre API DevOps
}

# --- URL Z API VERSION (na 100% działa) ---
$triggerUrl = "https://vsrm.dev.azure.com/$orgName/$projectName/_apis/release/releases/$releaseId/environments/$environmentId?api-version=7.1-preview.1"

# --- DANE DO WYSŁANIA (poprawny JSON) ---
$body = @{
    status = "inProgress"
    comment = "Trigger via PowerShell"
} | ConvertTo-Json -Compress  # "-Compress" usuwa zbędne spacje z JSON

# --- WYWOŁANIE API (z lepszym error handlingiem) ---
try {
    Write-Host "🔄 Wysyłam żądanie PATCH do Azure DevOps..."
    $response = Invoke-RestMethod -Uri $triggerUrl -Method Patch -Headers $headers -Body $body
    
    Write-Host "✅ SUKCES! Stage (Environment ID: $environmentId) został uruchomiony!"
    Write-Host "Status: $($response.status)"
    Write-Host "Pełna odpowiedź: $($response | ConvertTo-Json -Depth 10)"
} catch {
    Write-Host "❌ BŁĄD: Nie udało się wywołać Stage'a!"
    Write-Host "Status code: $($_.Exception.Response.StatusCode.value__)"
    Write-Host "Komunikat błędu: $($_.Exception.Message)"
    Write-Host "Szczegóły odpowiedzi: $($_.ErrorDetails.Message)"
}