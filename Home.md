public async Task<string> ScaffoldDbContextAsync()
{
    try
    {
        var script = @"
        Import-Module Microsoft.EntityFrameworkCore
        Scaffold-DbContext 'Server=myServerAddress;Database=myDataBase;User Id=myUsername;Password=myPassword;' Microsoft.EntityFrameworkCore.SqlServer -OutputDir ""C:\Path\To\Your\Output\Directory"" -Tables Table1, Table2, Table3
        ";

        var processStartInfo = new ProcessStartInfo
        {
            FileName = "powershell.exe",
            Arguments = $"-NoProfile -ExecutionPolicy Bypass -Command \"{script}\"",
            RedirectStandardOutput = true,
            RedirectStandardError = true,
            UseShellExecute = false,
            CreateNoWindow = true,
            WorkingDirectory = "C:\\Path\\To\\Your\\Output\\Directory" // Ustawienie pełnej ścieżki jako katalogu roboczego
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
