public class EntitiesConfigurations
{
    public class DefEntityConfiguration : IEntityConfiguration
    {
        public List<string> EntityNames => new List<string> { "DEF" };

        public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
    }

    public class GhiEntityConfiguration : IEntityConfiguration
    {
        public List<string> EntityNames => new List<string> { "GHI" };

        public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
    }

    public class VvvEntityConfiguration : IEntityConfiguration
    {
        public List<string> EntityNames => new List<string> { "VVV" };

        public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
    }
}
Użycie w ModelConfigurator
Następnie w ModelConfigurator możemy korzystać z tych klas konfiguracyjnych bez potrzeby dodatkowej fabryki. Przykładowo:

csharp
Copy code
public class ModelConfigurator : IModelConfigurator
{
    private readonly List<IEntityConfiguration> _entityConfigurations;

    public ModelConfigurator()
    {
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
        // Ignorowanie właściwości "ABC" dla wszystkich klas
        var entityTypes = typeof(MyDbContext).Assembly.GetTypes()
            .Where(t => t.IsClass && !t.IsAbstract && t.GetProperty("ABC") != null);

        foreach (var entityType in entityTypes)
        {
            var entityBuilder = modelBuilder.Entity(entityType);
            entityBuilder.Ignore("ABC");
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

Zaktualizowany interfejs IEntityConfiguration
Najpierw zaktualizujmy interfejs IEntityConfiguration, aby EntityName i IgnoredProperties były typu List<string>:

csharp
Copy code
public interface IEntityConfiguration
{
    List<string> EntityNames { get; }
    List<string> IgnoredProperties { get; }
}
Zaktualizowane klasy konfiguracji encji
Następnie zmodyfikujmy klasy konfiguracji encji, aby odzwierciedlały te zmiany:

csharp
Copy code
public class DefEntityConfiguration : IEntityConfiguration
{
    public List<string> EntityNames => new List<string> { "DEF" };

    public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
}

public class GhiEntityConfiguration : IEntityConfiguration
{
    public List<string> EntityNames => new List<string> { "GHI" };

    public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
}

public class VvvEntityConfiguration : IEntityConfiguration
{
    public List<string> EntityNames => new List<string> { "VVV" };

    public List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
}
Zaktualizowany ModelConfigurator
Na koniec zaktualizujmy ModelConfigurator, aby uwzględnił te zmiany:

csharp
Copy code
public class ModelConfigurator : IModelConfigurator
{
    private readonly List<IEntityConfiguration> _entityConfigurations;

    public ModelConfigurator(List<IEntityConfiguration> entityConfigurations)
    {
        _entityConfigurations = entityConfigurations;
    }

    public void Configure(ModelBuilder modelBuilder)
    {
        // Ignorowanie właściwości "ABC" dla wszystkich klas
        var entityTypes = typeof(MyDbContext).Assembly.GetTypes()
            .Where(t => t.IsClass && !t.IsAbstract && t.GetProperty("ABC") != null);

        foreach (var entityType in entityTypes)
        {
            var entityBuilder = modelBuilder.Entity(entityType);
            entityBuilder.Ignore("ABC");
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

Konfiguracja i użycie
Rejestracja konfiguracji
Następnie musisz zarejestrować konfiguracje w aplikacji, na przykład przy użyciu Dependency Injection:

csharp
Copy code
public void ConfigureServices(IServiceCollection services)
{
    // Rejestracja konfiguracji encji
    services.AddSingleton<IEntityConfiguration, DefEntityConfiguration>();
    services.AddSingleton<IEntityConfiguration, GhiEntityConfiguration>();
    services.AddSingleton<IEntityConfiguration, VvvEntityConfiguration>();

    services.AddScoped<IModelConfigurator, ModelConfigurator>();

    // Dodatkowe konfiguracje serwisów
    services.AddDbContext<MyDbContext>(options =>
        options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
}
Użycie w MyDbContext
W klasie MyDbContext możesz teraz użyć ModelConfigurator, aby zastosować konfigurację:

csharp
Copy code
public class MyDbContext : DbContext
{
    private readonly IModelConfigurator _modelConfigurator;

    public MyDbContext(DbContextOptions<MyDbContext> options, IModelConfigurator modelConfigurator)
        : base(options)
    {
        _modelConfigurator = modelConfigurator;
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Wywołanie metody konfiguracyjnej
        _modelConfigurator.Configure(modelBuilder);
    }
}