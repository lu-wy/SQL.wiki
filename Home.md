using Newtonsoft.Json;

public static Dictionary<string, string> JsonToDictionary(string json)
{
    if (string.IsNullOrWhiteSpace(json))
        return new Dictionary<string, string>();
    
    try
    {
        var items = JsonConvert.DeserializeObject<List<dynamic>>(json);
        var dict = new Dictionary<string, string>();
        
        foreach (var item in items)
        {
            string key = item.nazwaKolumny;
            string value = item.nazwaNaKtoraMapujemy;
            dict[key] = value;
        }
        
        return dict;
    }
    catch
    {
        return new Dictionary<string, string>();
    }
}