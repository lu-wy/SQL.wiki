using System.Diagnostics;

public class DbContextGenerator
{
    private readonly string _connectionString;
    private readonly string _outputDirectory;
    private readonly string _tables;
    
    public DbContextGenerator(string connectionString, string outputDirectory, string tables)
    {
        _connectionString = connectionString;
        _outputDirectory = outputDirectory;
        _tables = tables;
    }

    public void DbMapEF()
    {
        var processStartInfo = new ProcessStartInfo
        {
            FileName = "dotnet",
            Arguments = $"ef dbcontext scaffold \"{_connectionString}\" Microsoft.EntityFrameworkCore.SqlServer -o {_outputDirectory} -t {_tables}",
            RedirectStandardOutput = true,
            RedirectStandardError = true,
            UseShellExecute = false,
            CreateNoWindow = true
        };

        using (var process = Process.Start(processStartInfo))
        {
            if (process == null)
            {
                throw new InvalidOperationException("Process could not be started.");
            }
            
            string output = process.StandardOutput.ReadToEnd();
            string error = process.StandardError.ReadToEnd();
            
            process.WaitForExit();

            if (process.ExitCode != 0)
            {
                throw new Exception($"Command failed with exit code {process.ExitCode}: {error}");
            }

            Console.WriteLine(output);
        }
    }
}
