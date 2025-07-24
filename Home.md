var values = properties.Select(p => 
    $"\"{Convert.ToString(p.GetValue(item))?.Replace("\"", "\"\"")}\"");