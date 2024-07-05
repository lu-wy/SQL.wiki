public async Task<string> ScaffoldDbContextAsync()
{
    try
    {
        var processStartInfo = new ProcessStartInfo
        {
            FileName = "dotnet",
            Arguments = "ef dbcontext scaffold \"Server=myServerAddress;Database=myDataBase;User Id=myUsername;Password=myPassword;\" Microsoft.EntityFrameworkCore.SqlServer -o \"C:\\Path\\To\\Your\\Project\\Models\" -t Table1 Table2 Table3",
            RedirectStandardOutput = true,
            RedirectStandardError = true,
            UseShellExecute = false,
            CreateNoWindow = true,
            WorkingDirectory = "C:\\Path\\To\\Your\\Project\\Models" // Ustawienie pełnej ścieżki jako katalogu roboczego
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
