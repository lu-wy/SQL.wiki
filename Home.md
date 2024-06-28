public class ModelConfigurator : IModelConfigurator
{
    private readonly List<IEntityConfiguration> _entityConfigurations;
    private readonly IIgnoredPropertiesConfiguration _ignoreAllConfiguration;

    public ModelConfigurator()
    {
        _ignoreAllConfiguration = new IgnoreAllConfiguration();

        _entityConfigurations = new List<IEntityConfiguration>
        {
            new DefEntityConfiguration(),
            new GhiEntityConfiguration(),
            new VvvEntityConfiguration()
            // Dodaj więcej konfiguracji tutaj, jeśli są potrzebne
        };
    }

    public void Configure(ModelBuilder modelBuilder)
    {
        // Ignorowanie właściwości zdefiniowanych w IgnoreAllConfiguration dla wszystkich klas
        var ignoredProperties = _ignoreAllConfiguration.IgnoredProperties;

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
