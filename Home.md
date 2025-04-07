using System.Text;

public static string ToCsv<T>(IEnumerable<T> items, string separator = ",")
{
    var properties = typeof(T).GetProperties();
    var csv = new StringBuilder();

    // Nagłówki kolumn
    csv.AppendLine(string.Join(separator, properties.Select(p => p.Name)));

    // Dane
    foreach (var item in items)
    {
        var values = properties.Select(p => 
            $"\"{p.GetValue(item)?.ToString()?.Replace("\"", "\"\"")}\"");
        csv.AppendLine(string.Join(separator, values));
    }

    return csv.ToString();
}

// Użycie:
var persons = new List<Person> { /* ... */ };
File.WriteAllText("output.csv", ToCsv(persons));