static async Task GenerateAndSaveEmbeddings(string pgConnString, List<Dictionary<string, string>> models, HttpClient httpClient)
{
    await using var pgConn = new NpgsqlConnection(pgConnString);
    await pgConn.OpenAsync();
    
    Console.WriteLine("Generowanie embeddingów...");
    
    foreach (var model in models)
    {
        var measureName = model.GetValueOrDefault("MeasureName", "");
        var attributeName = model.GetValueOrDefault("AttributeName", "");
        var modelName = model.GetValueOrDefault("ModelName", "");
        var sourceColumn = model.GetValueOrDefault("SourceColumn", "");
        var description = model.GetValueOrDefault("Description", "");
        var formatString = model.GetValueOrDefault("FormatString", "");
        
        // Buduj naturalne zdanie zależne od typu
        string textToEmbed;
        
        if (!string.IsNullOrEmpty(measureName))
        {
            textToEmbed = $"{measureName} is a measure";
            if (!string.IsNullOrEmpty(modelName))
                textToEmbed += $" in the {modelName} model";
            if (!string.IsNullOrEmpty(sourceColumn))
                textToEmbed += $", coming from the {sourceColumn} column";
            if (!string.IsNullOrEmpty(description))
                textToEmbed += $". {description}";
            if (!string.IsNullOrEmpty(formatString))
                textToEmbed += $" Format: {formatString}.";
        }
        else if (!string.IsNullOrEmpty(attributeName))
        {
            textToEmbed = $"{attributeName} is an attribute";
            if (!string.IsNullOrEmpty(modelName))
                textToEmbed += $" in the {modelName} model";
            if (!string.IsNullOrEmpty(sourceColumn))
                textToEmbed += $", stored in {sourceColumn} column";
            if (!string.IsNullOrEmpty(description))
                textToEmbed += $". {description}";
        }
        else
        {
            textToEmbed = description;
        }
        
        Console.WriteLine($"Embedding: {textToEmbed}"); // Debug
        
        var embedRequest = new { model = "nomic-embed-text", input = textToEmbed };
        var response = await httpClient.PostAsync("/api/embed", 
            new StringContent(JsonSerializer.Serialize(embedRequest), Encoding.UTF8, "application/json"));
        
        // ... reszta kodu
    }
}