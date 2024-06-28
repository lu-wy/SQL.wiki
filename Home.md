public interface IIgnoredPropertiesConfiguration
{
    List<string> IgnoredProperties { get; }
}

public interface IEntityConfiguration : IIgnoredPropertiesConfiguration
{
    List<string> EntityNames { get; }
}
Implementacja Klas Zagnieżdżonych w EntitiesConfigurations
csharp
Copy code
public class EntitiesConfigurations
{
    public class IgnoreForAll : IIgnoredPropertiesConfiguration
    {
        public List<string> IgnoredProperties { get; } = new List<string> { "ABC", "ABC2" };
    }

    public class IgnoreHashColumns : IEntityConfiguration
    {
        public List<string> IgnoredProperties { get; } = new List<string> { "ABC", "ABC2" };
        public List<string> EntityNames { get; } = new List<string> { "DEF", "GHI", "VVV" };
    }

    public class DefEntityConfiguration : IEntityConfiguration
    {
        public List<string> IgnoredProperties { get; } = new List<string> { "ABC", "ABC2" };
        public List<string> EntityNames { get; } = new List<string> { "DEF" };
    }

    public class GhiEntityConfiguration : IEntityConfiguration
    {
        public List<string> IgnoredProperties { get; } = new List<string> { "ABC", "ABC2" };
        public List<string> EntityNames { get; } = new List<string> { "GHI" };
    }

    public class VvvEntityConfiguration : IEntityConfiguration
    {
        public List<string> IgnoredProperties { get; } = new List<string> { "ABC", "ABC2" };
        public List<string> EntityNames { get; } = new List<string> { "VVV" };
    }
}
Aktualizacja ModelConfigurator
Teraz zaktualizujemy ModelConfigurator, aby wykorzystywał nową strukturę:

csharp
Copy code
public class ModelConfigurator : IModelConfigurator
{
    private readonly IIgnoredPropertiesConfiguration _ignoreForAllConfiguration;
    private readonly List<IEntityConfiguration> _entityConfigurations;

    public ModelConfigurator()
    {
        _ignoreForAllConfiguration = new EntitiesConfigurations.IgnoreForAll();

        _entityConfigurations = new List<IEntityConfiguration>
        {
            new EntitiesConfigurations.DefEntityConfiguration(),
            new EntitiesConfigurations.GhiEntityConfiguration(),
            new EntitiesConfigurations.VvvEntityConfiguration()
            // Dodaj więcej konfiguracji tutaj, jeśli są potrzebne
        };
    }

    public void Configure(ModelBuilder modelBuilder)
    {
        // Ignorowanie właściwości zdefiniowanych w IgnoreForAll dla wszystkich klas
        var ignoredProperties = _ignoreForAllConfiguration.IgnoredProperties;

        var entityTypes = typeof(MyDbContext).Assembly.GetTypes()
            .Where(t => t.IsClass && !t.IsAbstract && ignoredProperties.Any(prop => t.GetProperty(prop) != null));

        foreach (var entityType in entityTypes)
        {
            var entityBuilder = modelBuilder.Entity(entityType);
            foreach (var ignoredProperty in ignoredProperties)
            {
                entityBuilder.Ignore(ignoredProperty);
            }
        }

        // Dodatkowe konfiguracje dla wybranych klas
        foreach (var entityConfiguration in _entityConfigurations)
        {
            foreach (var entityName in entityConfiguration.EntityNames)
            {
                var entityType = typeof(MyDbContext).Assembly.GetTypes()
                    .FirstOrDefault(t => t.Name == entityName);

                if (entityType != null)
                {
                    var entityBuilder = modelBuilder.Entity(entityType);
                    foreach (var ignoredProperty in entityConfiguration.IgnoredProperties)
                    {
                        entityBuilder.Ignore(ignoredProperty);
                    }
                }
            }
        }
    }
}
Rejestracja w Program.cs
W Program.cs należy zarejestrować ModelConfigurator oraz zdefiniować sposób, w jaki aplikacja będzie korzystać z tej konfiguracji:

csharp
Copy code
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Konfiguracja Seriloga z pliku konfiguracyjnego
Log.Logger = new LoggerConfiguration()
    .ReadFrom.Configuration(builder.Configuration)
    .CreateLogger();

// Dodaj Seriloga do rejestracji logowania
builder.Host.UseSerilog();

// Rejestracja usług
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddScoped<ICustomLogger, CustomLogger>();
builder.Services.AddScoped<IModelConfigurator, ModelConfigurator>();

var app = builder.Build();

// Middleware, Routing itp.
app.UseSerilogRequestLogging();

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapControllers();
app.Run();