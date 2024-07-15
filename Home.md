using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using NUnit.Framework;
using MyApp; // Zakładam, że Twój główny projekt nazywa się MyApp
using MyApp.Data; // Zakładam, że Twój kontekst bazy danych znajduje się w namespace MyApp.Data

namespace MyApp.IntegrationTests
{
    [TestFixture]
    public class DatabaseConnectionTests
    {
        private IServiceProvider _serviceProvider;

        [SetUp]
        public void Setup()
        {
            var host = Host.CreateDefaultBuilder()
                .ConfigureAppConfiguration((context, config) =>
                {
                    config.AddJsonFile("appsettings.json");
                })
                .ConfigureServices((context, services) =>
                {
                    services.AddDbContext<MyDbContext>(options =>
                        options.UseSqlServer(context.Configuration.GetConnectionString("DefaultConnection")));
                    // Dodaj inne zależności, jeśli potrzebne
                })
                .Build();

            _serviceProvider = host.Services;
        }

        [Test]
        public void CanConnectToDatabase()
        {
            using (var scope = _serviceProvider.CreateScope())
            {
                var dbContext = scope.ServiceProvider.GetRequiredService<MyDbContext>();

                try
                {
                    dbContext.Database.OpenConnection();
                    Assert.AreEqual(System.Data.ConnectionState.Open, dbContext.Database.GetDbConnection().State);
                }
                catch (Exception ex)
                {
                    Assert.Fail($"Could not connect to the database. Exception: {ex.Message}");
                }
                finally
                {
                    dbContext.Database.CloseConnection();
                }
            }
        }
    }
}
