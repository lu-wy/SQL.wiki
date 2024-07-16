using System.Diagnostics;
using System.IO;
using System.Threading.Tasks;

public async Task RunDbContextScaffoldAsync(string commandFilePath, string workingDirectory)
{
    string command = await File.ReadAllTextAsync(commandFilePath);
    Console.WriteLine("Command: " + command);

    // Podziel na części
    string[] commandParts = command.Split(new[] { ' ' }, 2);
    string arguments = commandParts[1]; // Druga część to argumenty

    var processStartInfo = new ProcessStartInfo
    {
        FileName = @"C:\Program Files\dotnet\dotnet.exe", // Pełna ścieżka do dotnet
        Arguments = arguments,
        RedirectStandardOutput = true,
        RedirectStandardError = true,
        UseShellExecute = false,
        CreateNoWindow = true,
        WorkingDirectory = workingDirectory
    };

    using (var process = new Process { StartInfo = processStartInfo })
    {
        process.Start();

        string output = await process.StandardOutput.ReadToEndAsync();
        string error = await process.StandardError.ReadToEndAsync();
        await process.WaitForExitAsync();

        Console.WriteLine("Output: " + output);
        Console.WriteLine("Error: " + error);
    }
}
