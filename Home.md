# Wyszukanie ID środowiska (stage'a)
    $targetEnvironment = $response.environments | Where-Object { $_.name -eq $targetStageName }

    if (-not $targetEnvironment) {
        Write-Host "❌ Nie znaleziono stage'a o nazwie '$targetStageName'" -ForegroundColor Red
        return
    }

    $environmentId = $targetEnvironment.id

    # Uruchomienie wybranego stage'a
    $deployUrl = "$baseUrl/$projectName/_apis/release/releases/$releaseId/environments/$environmentId?api-version=6.0"
    $deployBody = @{ status = "inProgress" } | ConvertTo-Json

    Invoke-RestMethod -Uri $deployUrl -Method Patch -Headers $headers -Body $deployBody

    Write-Host "🚀 Stage '$targetStageName' został uruchomiony ręcznie!"