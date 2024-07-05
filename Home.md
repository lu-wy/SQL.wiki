public async Task<IActionResult> GenerateModelsForTables(List<string> tables = null)
{
    try
    {
        // Utwórz listę tabel do użycia w komendzie
        string tableArgs = tables != null && tables.Any() ? "-t " + string.Join(" ", tables) : "";

        // Utwórz skrypt PowerShell do uruchomienia komendy dotnet ef dbcontext scaffold
        string script = @"
$connectionString = 'Your_Connection_String'
$outputDir = 'C:\Path\To\Your\Project\Models'
$dotnetCommand = 'dotnet'
$scaffoldCommand = ""$dotnetCommand ef dbcontext scaffold `\"$connectionString`\" Microsoft.EntityFrameworkCore.SqlServer -o `\"$outputDir`\" $tableArgs""

Invoke-Expression -Command $scaffoldCommand
";

        // Ustaw parametry procesu PowerShell
        var processStartInfo = new ProcessStartInfo
        {
            FileName = "powershell.exe",
            Arguments = $"-NoProfile -ExecutionPolicy Bypass -Command \"{script}\"",
            RedirectStandardOutput = true,
            RedirectStandardError = true,
            UseShellExecute = false,
            CreateNoWindow = true,
            WorkingDirectory = Directory.GetCurrentDirectory() // Katalog roboczy aplikacji
        };

        // Uruchom proces PowerShell
        var process = new Process { StartInfo = processStartInfo };
        process.Start();

        // Odczytaj dane wyjściowe i obsłuż błędy
        string output = await process.StandardOutput.ReadToEndAsync();
        string error = await process.StandardError.ReadToEndAsync();
        await process.WaitForExitAsync();

        if (process.ExitCode != 0)
        {
            throw new Exception($"Command failed with exit code {process.ExitCode}: {error}");
        }

        return Ok("Models generated successfully.");
    }
    catch (Exception ex)
    {
        return StatusCode(500, $"Internal server error: {ex.Message}");
    }
}
