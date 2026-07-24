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
            // Każdy item to obiekt z jedną właściwością
            var property = ((JObject)item).Properties().FirstOrDefault();
            if (property != null)
            {
                string key = property.Name;        // np. "abc"
                string value = property.Value.ToString(); // np. "def"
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