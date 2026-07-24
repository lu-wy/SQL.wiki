using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

public static Dictionary<string, string> JsonToDictionary(string json)
{
    if (string.IsNullOrWhiteSpace(json))
        return new Dictionary<string, string>();
    
    try
    {
        var array = JArray.Parse(json);
        var dict = new Dictionary<string, string>();
        
        foreach (var item in array)
        {
            string key = item["nazwaKolumny"]?.ToString();
            string value = item["nazwaNaKtoraMapujemy"]?.ToString();
            
            if (!string.IsNullOrEmpty(key) && !string.IsNullOrEmpty(value))
            {
                dict[key] = value;
            }
        }
        
        return dict;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Błąd parsowania JSON: {ex.Message}");
        return new Dictionary<string, string>();
    }
}