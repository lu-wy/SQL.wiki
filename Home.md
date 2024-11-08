using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.Hosting;
using System;
using System.Linq;
using System.Security.Cryptography.X509Certificates;

var builder = WebApplication.CreateBuilder(args);

// Konfiguracja Kestrela i certyfikatu
builder.WebHost.ConfigureKestrel((context, options) =>
{
    var certificate = FindCertificateForServerAuthentication();

    if (certificate == null)
    {
        throw new Exception("Certyfikat dla autentykacji serwera nie został znaleziony.");
    }

    // Skonfiguruj Kestrel do używania certyfikatu dla HTTPS
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.UseHttps(certificate);
    });
});

// Dodaj inne usługi do aplikacji
builder.Services.AddControllers();

var app = builder.Build();

// Ustawienia aplikacji
app.UseHttpsRedirection();
app.MapControllers();

app.Run();

// Funkcja do znajdowania certyfikatu z odpowiednim przeznaczeniem
static X509Certificate2 FindCertificateForServerAuthentication()
{
    // Otwórz magazyn certyfikatów "CurrentUser\My"
    var store = new X509Store(StoreLocation.CurrentUser);
    store.Open(OpenFlags.ReadOnly);

    // Przeszukaj certyfikaty i znajdź ten, który ma EKU dla Server Authentication
    var certificate = store.Certificates
        .Cast<X509Certificate2>()
        .FirstOrDefault(cert =>
            cert.Extensions
                .Cast<X509Extension>()
                .Any(ext =>
                    ext.Oid.Value == "2.5.29.37" && // EKU OID
                    ext.Format(false).Contains("1.3.6.1.5.5.7.3.1"))); // Server Authentication OID

    store.Close();

    return certificate;
}
