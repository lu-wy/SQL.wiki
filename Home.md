public void MapPropertyNamesInPlace<T>(List<T> items, Dictionary<string, string> mapping)
{
    if (mapping == null || mapping.Count == 0 || items == null)
        return;
    
    var properties = typeof(T).GetProperties()
        .ToDictionary(p => p.Name, p => p);
    
    foreach (var item in items)
    {
        // Dla każdego mapowania
        foreach (var kvp in mapping)
        {
            if (properties.TryGetValue(kvp.Key, out PropertyInfo sourceProp) &&
                properties.TryGetValue(kvp.Value, out PropertyInfo targetProp) &&
                targetProp.CanWrite)
            {
                var value = sourceProp.GetValue(item);
                targetProp.SetValue(item, value);
            }
        }
    }
}