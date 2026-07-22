/// <summary>
/// Konwertuje strumień Arrow na List<List<object>>.
/// Każdy wewnętrzny List to jeden wiersz, a elementy to wartości w kolumnach.
/// </summary>
/// <param name="reader">Czytnik Arrow</param>
/// <returns>Lista wierszy, gdzie każdy wiersz to lista wartości</returns>
private List<List<object>> ConvertArrowToList(ArrowStreamReader reader)
{
    var result = new List<List<object>>();
    bool isFirstBatch = true;
    int columnCount = 0;

    while (true)
    {
        var batch = reader.ReadNextRecordBatch();
        if (batch == null) break;

        // Dla pierwszej partii - zapamiętujemy liczbę kolumn
        if (isFirstBatch)
        {
            columnCount = batch.Schema.FieldsList.Count;
            isFirstBatch = false;
        }

        // Konwertujemy IEnumerable do listy dla szybszego dostępu
        var arrays = batch.Arrays.ToList();

        // Przetwarzamy każdy wiersz
        for (int rowIndex = 0; rowIndex < batch.Length; rowIndex++)
        {
            var row = new List<object>(columnCount);
            
            for (int colIndex = 0; colIndex < columnCount; colIndex++)
            {
                var array = arrays[colIndex];
                var value = GetValueFromArray(array, rowIndex);
                row.Add(value ?? DBNull.Value);
            }
            
            result.Add(row);
        }
    }

    return result;
}