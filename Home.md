public class EntitiesConfigurations
{
    public class IEntityConfigurationBase : IEntityConfiguration
    {
        public virtual List<string> IgnoredProperties => new List<string>();
        public virtual List<string> EntityNames => new List<string>();
    }

    public class IgnoreAll : IEntityConfigurationBase
    {
        public override List<string> IgnoredProperties => new List<string> { "ABC", "ABC2" };
    }

    public class DefEntityConfiguration : IgnoreAll
    {
        public override List<string> EntityNames => new List<string> { "DEF" };
    }

    public class GhiEntityConfiguration : IgnoreAll
    {
        public override List<string> EntityNames => new List<string> { "GHI" };
    }

    public class VvvEntityConfiguration : IgnoreAll
    {
        public override List<string> EntityNames => new List<string> { "VVV" };
    }
}
Zaktualizowany ModelConfigurator
Teraz możemy zaktualizować ModelConfigurator, aby korzystał z tej struktury dziedziczenia, aby automatycznie uwzględnić odpowiednie właściwości ignorowane dla poszczególnych konfiguracji:

csharp
Copy code
public class ModelConfigurator : IModelConfigurator
{
    private readonly List<IEntityConfiguration> _entityConfigurations;

    public ModelConfigurator()
    {
        _entityConfigurations = new List<IEntityConfiguration>
        {
            new EntitiesConfigurations.IgnoreAll(),
            new EntitiesConfigurations.DefEntityConfiguration(),
            new EntitiesConfigurations.GhiEntityConfiguration(),
            new EntitiesConfigurations.VvvEntityConfiguration()
            // Dodaj więcej konfiguracji tutaj, jeśli są potrzebne
        };
    }

    public void Configure(ModelBuilder modelBuilder)
    {
        // Ignorowanie właściwości zdefiniowanych w IgnoreAll dla wszystkich klas
        var ignoredProperties = _entityConfigurations
            .OfType<EntitiesConfigurations.IEntityConfigurationBase>()
            .SelectMany(config => config.IgnoredProperties)
            .Distinct();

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