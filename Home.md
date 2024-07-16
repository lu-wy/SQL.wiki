# Skrypt PowerShell: script1.ps1

# Konfiguracja ścieżki do dotnet, jeśli potrzebne
$dotnetPath = "C:\Program Files\dotnet\dotnet.exe"

# Connection string i inne argumenty
$connectionString = "Data Source=DB.PL,51705;Initial Catalog=AAA_a;Integrated Security=True;Encrypt=False;"
$outputDir = "Models"
$table = "ABC"
$force = "--force"

# Komenda do uruchomienia
$command = "$dotnetPath ef dbcontext scaffold `"$connectionString`" Microsoft.EntityFrameworkCore.SqlServer -o $outputDir -t $table $force"

# Wyświetlenie komendy (opcjonalne, do debugowania)
Write-Host "Running command: $command"

# Uruchomienie komendy
Invoke-Expression $command
