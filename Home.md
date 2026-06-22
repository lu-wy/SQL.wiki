  // 🔄 Konwersja string → DateTime
        var dateString = row.GetValueOrDefault("modifieddate");
        DateTime? dateValue = null;
        
        if (!string.IsNullOrEmpty(dateString))
        {
            // Próbujemy sparsować - obsługuje wiele formatów
            if (DateTime.TryParse(dateString, out DateTime parsed))
            {
                dateValue = parsed;
            }
            else if (DateTime.TryParseExact(dateString, new[] { 
                "yyyy-MM-dd HH:mm:ss", 
                "yyyy-MM-ddTHH:mm:ss",
                "MM/dd/yyyy HH:mm:ss",
                "dd-MM-yyyy HH:mm:ss"
            }, System.Globalization.CultureInfo.InvariantCulture, 
            System.Globalization.DateTimeStyles.None, out DateTime parsedExact))
            {
                dateValue = parsedExact;
            }
        }
        
        // Wstaw jako TIMESTAMP (lub NULL jeśli nie udało się sparsować)
        if (dateValue.HasValue)
        {
            writer.Write(dateValue.Value, NpgsqlDbType.Timestamp);
        }
        else
        {
            writer.Write(DBNull.Value, NpgsqlDbType.Timestamp);
        }
    }