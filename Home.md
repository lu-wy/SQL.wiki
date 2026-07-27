public void MapColumnNamesInPlace(List<object> columnNames, Dictionary<string, string> mapping)
{
    if (mapping == null || mapping.Count == 0)
        return;
    
    for (int i = 0; i < columnNames.Count; i++)
    {
        string columnName = columnNames[i]?.ToString();
        
        if (!string.IsNullOrEmpty(columnName) && mapping.TryGetValue(columnName, out string newName))
        {
            columnNames[i] = newName;
        }
    }
}