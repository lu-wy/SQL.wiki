private DataTable ConvertArrowToDataTable(ArrowStreamReader reader)
{
    var dataTable = new DataTable();
    bool isFirstBatch = true;
    int batchCounter = 0;

    while (true)
    {
        var batch = reader.ReadNextRecordBatch();
        if (batch == null) break;

        batchCounter++;
        Console.WriteLine($"=== BATCH {batchCounter} ===");
        Console.WriteLine($"Liczba wierszy: {batch.Length}");
        Console.WriteLine($"Liczba kolumn: {batch.Schema.FieldsList.Count}");

        // Wypisz nazwy kolumn i typy
        foreach (var field in batch.Schema.FieldsList)
        {
            Console.WriteLine($"Kolumna: {field.Name}, Typ: {field.DataType.TypeId}");
        }

        // Dla pierwszej partii - wypisz pierwsze 5 wierszy w surowej postaci
        if (isFirstBatch)
        {
            var arrays = batch.Arrays.ToList();
            
            Console.WriteLine("\n=== PIERWSZYCH 5 WIERSZY (SUROWE DANE) ===");
            int maxRows = Math.Min(5, batch.Length);
            
            for (int rowIdx = 0; rowIdx < maxRows; rowIdx++)
            {
                Console.WriteLine($"Wiersz {rowIdx}:");
                for (int colIdx = 0; colIdx < arrays.Count; colIdx++)
                {
                    var array = arrays[colIdx];
                    var field = batch.Schema.FieldsList[colIdx];
                    
                    // Pobierz surową wartość
                    object rawValue = GetRawValueFromArray(array, rowIdx);
                    Console.WriteLine($"  [{field.Name}] = {rawValue ?? "NULL"} (typ: {array.GetType().Name})");
                }
                Console.WriteLine();
            }
            isFirstBatch = false;
        }

        // Reszta konwersji do DataTable...
    }
    
    return dataTable;
}

// Metoda do pobierania surowych wartości (bardziej szczegółowa niż poprzednia)
private object GetRawValueFromArray(IArrowArray array, int index)
{
    if (array.IsNull(index))
        return "NULL";

    return array switch
    {
        BooleanArray a => a.GetValue(index),
        Int8Array a => a.GetValue(index),
        Int16Array a => a.GetValue(index),
        Int32Array a => a.GetValue(index),
        Int64Array a => a.GetValue(index),
        UInt8Array a => a.GetValue(index),
        UInt16Array a => a.GetValue(index),
        UInt32Array a => a.GetValue(index),
        UInt64Array a => a.GetValue(index),
        FloatArray a => a.GetValue(index),
        DoubleArray a => a.GetValue(index),
        StringArray a => a.GetString(index) ?? "NULL",
        Date32Array a => a.GetValue(index),
        Date64Array a => a.GetValue(index),
        TimestampArray a => a.GetValue(index),
        Decimal128Array a => a.GetValue(index),
        Decimal256Array a => a.GetValue(index),
        BinaryArray a => Convert.ToBase64String(a.GetBytes(index).ToArray()),
        FixedSizeBinaryArray a => Convert.ToBase64String(a.GetBytes(index).ToArray()),
        _ => $"*** NIEZNANY TYP: {array.GetType().Name} ***"
    };
}