AppDomain.CurrentDomain.UnhandledException += (sender, e) =>
{
    Exception ex = (Exception)e.ExceptionObject;
    string log = $"[{DateTime.Now:HH:mm:ss}] {ex.GetType().Name}: {ex.Message}\n{ex.StackTrace}\n\n";
    File.AppendAllText("errors.log", log);
    Console.WriteLine($"Błąd zapisany do errors.log");
};
// KONIEC