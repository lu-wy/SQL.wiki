# Zmienna środowiskowa z tokenem systemowym DevOps
$token = $env:SYSTEM_ACCESSTOKEN

# Parametry pipeline'u, który chcesz wywołać
$pipelineId = 1234                       # ID pipeline'u
$org = "twoja-organizacja"              # np. "myorg"
$project = "twoj-projekt"               # np. "MyProject"
$branch = "refs/heads/main"             # lub inna gałąź

# Endpoint
$uri = "https://dev.azure.com/$org/$project/_apis/pipelines/$pipelineId/runs?api-version=7.1-preview.1"

# Treść żądania
$body = @{
    resources = @{
        repositories = @{
            self = @{
                refName = $branch
            }
        }
    }
} | ConvertTo-Json -Depth 10

# Nagłówki z tokenem
$headers = @{
    Authorization = "Bearer $token"
    "Content-Type" = "application/json"
}

# Wysłanie żądania
$response = Invoke-RestMethod -Uri $uri -Method Post -Headers $headers -Body $body

# Wyświetlenie odpowiedzi
$response
