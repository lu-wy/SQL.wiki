Create a PowerShell script (script.ps1):

powershell
Copy code
dotnet ef dbcontext scaffold "Data Source=DB.PL,51705;Initial Catalog=AAA_a;Integrated Security=True;Encrypt=False;" Microsoft.EntityFrameworkCore.SqlServer -o Models -t ABC --force
Modify your C# code to run the script:

csharp
Copy code
var processStartInfo = new ProcessStartInfo
{
    FileName = "powershell.exe",
    Arguments = $"-NoProfile -ExecutionPolicy Bypass -File \"{workingDirectory}\\script.ps1\"",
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