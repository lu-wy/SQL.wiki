public class CsvGenerator
{
    private readonly string _dateTimeFormat = "yyyy-MM-dd HH:mm:ss";
    private readonly string _dateOnlyFormat = "yyyy-MM-dd";
    
    // Metoda pomocnicza
    private string FormatValue(object value)
    {
        if (value == null)
            return "";
            
        return value switch
        {
            DateTime dt => dt.ToString(_dateTimeFormat),
            DateTimeOffset dto => dto.ToString(_dateTimeFormat),
            DateOnly date => date.ToString(_dateOnlyFormat),
            TimeOnly time => time.ToString("HH:mm:ss"),
            _ => value.ToString() ?? ""
        };
    }
    
    // W Twojej metodzie:
    foreach (var item in items)
    {
        var values = properties
            .Where(p => !excludedProperties.Contains(p.Name, StringComparer.OrdinalIgnoreCase))
            .Select(p => 
            {
                var rawValue = p.GetValue(item);
                var formattedValue = FormatValue(rawValue);
                var escapedValue = formattedValue.Replace("\"", "\"\"");
                return $"\"{escapedValue}\"";
            });
        
        csv.AppendLine(string.Join(valueSeparator, values) + lineSeparator);
    }
}