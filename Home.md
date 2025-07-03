public static IDataProvider Create(string providerType)
        {
            return providerType.ToUpper() switch
            {
                "API" => new ApiDataProvider(),
                "DAX" => new DaxDataProvider(),
                "DB" => new DatabaseDataProvider(), // Pominięta implementacja dla brevity
                _ => throw new System.ArgumentException($"Nieznany typ providera: {providerType}")
            };
        }