1. Konfiguracja w Startup.cs lub Program.cs dla różnych środowisk
W ASP.NET Core, możesz łatwo dostosować połączenie do bazy danych w zależności od środowiska przy użyciu IConfiguration i profili środowiskowych.

Najpierw musisz ustawić różne połączenia w pliku appsettings.json dla każdego środowiska:

a. appsettings.json (dla wartości domyślnej)
json
Skopiuj kod
{
  "ConnectionStrings": {
    "env1": "YourDefaultConnectionStringHere"
  }
}
b. appsettings.Development.json
json
Skopiuj kod
{
  "ConnectionStrings": {
    "env1": "YourTSTConnectionStringHere"
  }
}
c. appsettings.Production.json
json
Skopiuj kod
{
  "ConnectionStrings": {
    "env1": "YourProdConnectionStringHere"
  }
}
d. appsettings.Uat.json
json
Skopiuj kod
{
  "ConnectionStrings": {
    "env1": "YourUatConnectionStringHere"
  }
}
W zależności od tego, w jakim środowisku uruchamiasz aplikację, będzie używana odpowiednia konfiguracja z appsettings.{Environment}.json.

2. Zmienna środowiskowa i konfiguracja w Program.cs
W pliku Program.cs (ASP.NET Core 8, gdzie konfiguracja jest tworzona za pomocą builder), ustawiasz odpowiednią konfigurację na podstawie środowiska. Możesz dostosować to tak, żeby zmiana połączenia zależała od aktywnego środowiska (tst, uat, prod).

csharp
Skopiuj kod
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Pobranie środowiska
var environment = builder.Environment.EnvironmentName;

// Dodanie DbContext z odpowiednim connection string w zależności od środowiska
builder.Services.AddDbContext<abc>(options =>
{
    var connectionStringKey = environment switch
    {
        "Development" => "env1",   // TST
        "Production" => "env3",    // PROD
        "UAT" => "env2",           // UAT
        _ => "env1",                // Domyślnie TST (lub inne domyślne środowisko)
    };
    options.UseSqlServer(builder.Configuration.GetConnectionString(connectionStringKey));
});

var app = builder.Build();

// Konfiguracja aplikacji
app.Run();
W tym przypadku, zależnie od środowiska, zmienia się klucz połączenia (env1, env2, env3), który jest używany do pobrania odpowiedniej wartości z appsettings.{Environment}.json.

3. Skrypty PowerShell (ps1)
Jeśli chcesz zautomatyzować zmianę konfiguracji i wykonać DbContext Scaffold przy użyciu PowerShella, możesz stworzyć 3 osobne skrypty, każdy dla innego środowiska (TST, UAT, PROD).

Przykład skryptu PowerShell dla środowiska TST (set-env-tst.ps1):
powershell
Skopiuj kod
# Ustawienie zmiennej środowiskowej
$env:ASPNETCORE_ENVIRONMENT = "Development"

# Uruchomienie aplikacji (lub wstrzymanie procesu przed scaffold)
Write-Host "Ustawiono środowisko: $env:ASPNETCORE_ENVIRONMENT"

# Możesz tu dodać komendy uruchamiające scaffold (jeśli potrzebne):
dotnet ef dbcontext scaffold "YourConnectionStringHere" Microsoft.EntityFrameworkCore.SqlServer --output-dir "Models" --context "abc"
Skrypt PowerShell dla UAT (set-env-uat.ps1):
powershell
Skopiuj kod
# Ustawienie zmiennej środowiskowej
$env:ASPNETCORE_ENVIRONMENT = "UAT"

# Uruchomienie aplikacji
Write-Host "Ustawiono środowisko: $env:ASPNETCORE_ENVIRONMENT"

# Scaffold
dotnet ef dbcontext scaffold "YourConnectionStringHere" Microsoft.EntityFrameworkCore.SqlServer --output-dir "Models" --context "abc"
Skrypt PowerShell dla PRODUKCJI (set-env-prod.ps1):
powershell
Skopiuj kod
# Ustawienie zmiennej środowiskowej
$env:ASPNETCORE_ENVIRONMENT = "Production"

# Uruchomienie aplikacji
Write-Host "Ustawiono środowisko: $env:ASPNETCORE_ENVIRONMENT"

# Scaffold
dotnet ef dbcontext scaffold "YourConnectionStringHere" Microsoft.EntityFrameworkCore.SqlServer --output-dir "Models" --context "abc"
W każdym z tych skryptów zmieniamy zmienną środowiskową ASPNETCORE_ENVIRONMENT i uruchamiamy odpowiednią komendę dotnet ef dbcontext scaffold.

4. Uruchamianie PowerShell
Możesz uruchamiać odpowiedni skrypt PowerShell na swoim komputerze lub w pipeline (np. CI/CD) w zależności od tego, jakie środowisko chcesz ustawić.

Na przykład w PowerShell możesz uruchomić skrypt set-env-tst.ps1 dla środowiska TST:

powershell
Skopiuj kod
.\set-env-tst.ps1
Dla UAT:

powershell
Skopiuj kod
.\set-env-uat.ps1
I dla produkcji:

powershell
Skopiuj kod
.\set-env-prod.ps1
5. Uruchamianie Scaffold w CI/CD
Jeśli to ma być część procesu CI/CD, możesz zintegrować te skrypty z pipelinem, np. w GitHub Actions, Azure DevOps, lub Jenkins, aby automatycznie ustawiały środowisko i generowały scaffold dla odpowiednich baz danych.