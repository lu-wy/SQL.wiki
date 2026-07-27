public List<T> MapPropertyNames<T>(List<T> items, Dictionary<string, string> mapping) where T : new()
{
    if (mapping == null || mapping.Count == 0)
        return items;
    
    var result = new List<T>();
    
    foreach (var item in items)
    {
        var newItem = new T();
        var properties = typeof(T).GetProperties();
        
        foreach (var prop in properties)
        {
            // Sprawdzamy czy właściwość ma być mapowana
            if (mapping.TryGetValue(prop.Name, out string newPropertyName))
            {
                // Szukamy właściwości docelowej
                var targetProp = properties.FirstOrDefault(p => p.Name == newPropertyName);
                if (targetProp != null && targetProp.CanWrite)
                {
                    var value = prop.GetValue(item);
                    targetProp.SetValue(newItem, value);
                }
            }
            else
            {
                // Kopiujemy wartość jeśli nie ma mapowania
                if (prop.CanWrite)
                {
                    var value = prop.GetValue(item);
                    prop.SetValue(newItem, value);
                }
            }
        }
        result.Add(newItem);
    }
    
    return result;
}