private List<List<object>> ConvertArrowToListWithHeaders(ArrowStreamReader reader)
{
    var result = new List<List<object>>();
    bool isFirstBatch = true;
    List<string> headers = null;

    while (true)
    {
        var batch = reader.ReadNextRecordBatch();
        if (batch == null) break;

        // Pobierz tablice (kolumny)
        var arrays = batch.Arrays.ToList();

        if (isFirstBatch)
        {
            // 1. DODAJ NAGŁÓWKI JAKO PIERWSZY WIERSZ
            headers = batch.Schema.FieldsList.Select(f => f.Name).ToList();
            result.Add(new List<object>(headers)); // <-- TO JEST KLUCZOWE!
            isFirstBatch = false;
        }

        // 2. DODAJ WIERSZE Z DANYMI
        for (int rowIndex = 0; rowIndex < batch.Length; rowIndex++)
        {
            var row = new List<object>(headers.Count);
            for (int colIndex = 0; colIndex < headers.Count; colIndex++)
            {
                var value = GetValueFromArray(arrays[colIndex], rowIndex);
                row.Add(value ?? DBNull.Value);
            }
            result.Add(row);
        }
    }

    return result;
}