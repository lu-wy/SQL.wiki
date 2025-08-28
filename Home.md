var values = properties.Select(p =>
{
    object? value = p.GetValue(item);
    if (value == null) return "\"\"";

    string stringValue;
    // Sprawdź typ i sformatuj odpowiednio
    if (value is DateTime dateTimeValue)
    {
        stringValue = dateTimeValue.ToString("yyyy-MM-dd HH:mm:ss");
    }
    else if (value is DateTime? nullableDateTime && nullableDateTime.HasValue)
    {
        stringValue = nullableDateTime.Value.ToString("yyyy-MM-dd HH:mm:ss");
    }
    else
    {
        // Dla wszystkich innych typów użyj standardowego ToString()
        stringValue = value.ToString();
    }

    // Zabezpiecz cudzysłowy i zwróć
    return $"\"{stringValue.Replace("\"", "\"\"")}\"";
});

csv.AppendLine(string.Join(valueSeparator, values) + lineSeparator);