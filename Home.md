public void MapColumnNamesInPlace<T>(List<T> rows, Dictionary<string, string> mapping)
{
    if (mapping == null || mapping.Count == 0 || rows == null || rows.Count == 0)
        return;
    
    // Zakładamy że pierwszy element to tablica/lista z nazwami kolumn
    var firstRow = rows[0];
    
    // Sprawdzamy czy to tablica obiektów
    if (firstRow is object[] headerArray)
    {
        for (int i = 0; i < headerArray.Length; i++)
        {
            string columnName = headerArray[i]?.ToString();
            
            if (!string.IsNullOrEmpty(columnName) && mapping.TryGetValue(columnName, out string newName))
            {
                headerArray[i] = newName;
            }
        }
    }
    // Sprawdzamy czy to lista obiektów
    else if (firstRow is List<object> headerList)
    {
        for (int i = 0; i < headerList.Count; i++)
        {
            string columnName = headerList[i]?.ToString();
            
            if (!string.IsNullOrEmpty(columnName) && mapping.TryGetValue(columnName, out string newName))
            {
                headerList[i] = newName;
            }
        }
    }
}