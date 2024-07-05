var script = @"
Import-Module .\path\to\your\project\packages\Microsoft.EntityFrameworkCore.Tools\tools\EntityFrameworkCore.psm1
Scaffold-DbContext 'Your_Connection_String' Microsoft.EntityFrameworkCore.SqlServer -OutputDir YourOutputDirectory
";

var processStartInfo = new ProcessStartInfo
{
    FileName = "powershell.exe",
    Arguments = $"-NoProfile -ExecutionPolicy Bypass -Command \"{script}\"",
    RedirectStandardOutput = true,
    RedirectStandardError = true,
    UseShellExecute = false,
    CreateNoWindow = true,
    WorkingDirectory = Path.GetDirectoryName(_outputDirectory) // Katalog z projektem
};

var process = new Process { StartInfo = processStartInfo };

process.Start();

string output = await process.StandardOutput.ReadToEndAsync();
string error = await process.StandardError.ReadToEndAsync();
await process.WaitForExitAsync();

if (process.ExitCode != 0)
{
    throw new Exception($"Command failed with exit code {process.ExitCode}: {error}");
}

Console.WriteLine(output);
