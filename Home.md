using System.Management.Automation;

string scriptPath = @"C:\path\to\your\script.ps1";
string scriptContent = System.IO.File.ReadAllText(scriptPath);

using (PowerShell ps = PowerShell.Create())
{
    ps.AddScript(scriptContent);
    var results = ps.Invoke();

    foreach (var result in results)
    {
        Console.WriteLine(result);
    }

    if (ps.HadErrors)
    {
        foreach (var error in ps.Streams.Error)
        {
            Console.WriteLine("Error: " + error.ToString());
        }
    }
}
