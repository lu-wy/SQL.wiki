var buildProcessInfo = new ProcessStartInfo
{
    FileName = "dotnet",
    Arguments = "build",
    RedirectStandardOutput = true,
    RedirectStandardError = true,
    UseShellExecute = false,
    CreateNoWindow = true
};

using (var buildProcess = new Process { StartInfo = buildProcessInfo })
{
    buildProcess.OutputDataReceived += (sender, e) =>
    {
        if (!string.IsNullOrEmpty(e.Data))
        {
            Console.WriteLine("Output: " + e.Data);
            // Tutaj możesz dodać kod do przetwarzania danych wyjściowych budowania
        }
    };

    buildProcess.ErrorDataReceived += (sender, e) =>
    {
        if (!string.IsNullOrEmpty(e.Data))
        {
            Console.WriteLine("Error: " + e.Data);
            // Tutaj możesz dodać kod do przetwarzania danych błędów budowania
        }
    };

    buildProcess.Start();

    // Rozpoczęcie odbierania danych wyjściowych i błędów asynchronicznie
    buildProcess.BeginOutputReadLine();
    buildProcess.BeginErrorReadLine();

    buildProcess.WaitForExit();
    // Po zakończeniu procesu budowania, możesz przetwarzać wyniki
    Console.WriteLine("Exit code: " + buildProcess.ExitCode);
}
