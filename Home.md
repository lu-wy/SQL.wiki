public async Task<string> ScaffoldDbContextAsync()
{
    try
    {
        var projectPath = "C:\\Path\\To\\Your\\Project"; // Ścieżka do folderu zawierającego plik projektu (*.csproj)
        var outputPath = "C:\\Path\\To\\Your\\Output\\Directory"; // Ścieżka do folderu, gdzie chcesz wygenerować modele

        var script = @"
        dotnet ef dbcontext scaffold 'Server=myServerAddress;Database=myDataBase;User Id=myUsername;Password=myPassword;' Microsoft.EntityFrameworkCore.SqlServer -o ""{0}"" -t Table1 Table2 Table3 --project ""{1}""
        ";

        script = string.Format(script, outputPath, projectPath);

        var processStartInfo = new ProcessStartInfo
        {
            FileName = "powershell.exe",
            Arguments = $"-NoProfile -ExecutionPolicy Bypass -Command \"{script}\"",
            RedirectStandardOutput = true,
            RedirectStandardError = true,
            UseShellExecute = false,
            CreateNoWindow = true,
            WorkingDirectory = outputPath // Ustawienie pełnej ścieżki jako katalogu roboczego
        };

        using (var process = new Process { StartInfo = processStartInfo })
        {
            process.Start();

            // Odczytanie wyników asynchronicznie
            string output = await process.StandardOutput.ReadToEndAsync();
            string error = await process.StandardError.ReadToEndAsync();

            // Oczekiwanie na zakończenie procesu
            await process.WaitForExitAsync();

            // Sprawdzenie kodu wyjścia
            if (process.ExitCode != 0)
            {
                throw new Exception($"Command failed with exit code {process.ExitCode}: {error}");
            }

            return output;
        }
    }
    catch (Exception ex)
    {
        throw new Exception($"Error running scaffold command: {ex.Message}");
    }
}
