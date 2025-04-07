using System.Text;

public static string ToCustomCsv<T>(IEnumerable<T> items)
{
    var properties = typeof(T).GetProperties();
    var csv = new StringBuilder();
    const string valueSeparator = ";";
    const string lineSeparator = "%^";

    // Nagłówki kolumn
    csv.AppendLine(string.Join(valueSeparator, properties.Select(p => p.Name)));

    // Dane
    foreach (var item in items)
    {
        var values = properties.Select(p => 
            $"\"{p.GetValue(item)?.ToString()?.Replace("\"", "\"\"")}\"");
        csv.Append(string.Join(valueSeparator, values));
        csv.Append(lineSeparator); // Unikalny separator linii
    }

    return csv.ToString();
}

// Użycie:
var data = new List<MyClass> { /* ... */ };
File.WriteAllText("output.csv", ToCustomCsv(data));