public static class SchemaHelper
{
    public static (string TableName, string SchemaName) GetTableAndSchemaName<T>(DbContext context) where T : class
    {
        // Uzyskaj model
        var model = context.Model;

        // Znajdź typ encji T
        var entityType = model.FindEntityType(typeof(T));
        if (entityType != null)
        {
            // Odczytaj nazwę tabeli
            var tableName = entityType.GetTableName();
            // Odczytaj nazwę schematu
            var schemaName = entityType.GetSchema();

            return (tableName, schemaName);
        }

        throw new InvalidOperationException($"Encja {typeof(T).Name} nie została znaleziona w modelu.");
    }
}