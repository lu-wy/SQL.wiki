public class ModelConfigurator : IModelConfigurator
{
    private readonly List<IEntityConfiguration> _entityConfigurations;

    public ModelConfigurator(List<IEntityConfiguration> entityConfigurations)
    {
        _entityConfigurations = entityConfigurations;
    }

    public void Configure(ModelBuilder modelBuilder)
    {
        // Ignorowanie "ABC" dla wszystkich klas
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
            var entityType = typeof(MyDbContext).Assembly.GetTypes()
                .FirstOrDefault(t => t.Name == entityConfiguration.EntityName);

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
