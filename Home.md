using System;
using System.Data;
using System.Linq;
using Apache.Arrow;
using Apache.Arrow.Types;

/// <summary>
/// Pobiera wartość z tablicy Arrow na podstawie indeksu.
/// Obsługuje wszystkie typy Arrow, w tym DictionaryArray (kompresja słownikowa).
/// </summary>
/// <param name="array">Tablica Arrow</param>
/// <param name="index">Indeks wiersza</param>
/// <returns>Wartość jako object lub DBNull.Value dla nulla</returns>
private object GetValueFromArray(IArrowArray array, int index)
{
    // Sprawdź czy wartość jest nullem
    if (array.IsNull(index))
        return DBNull.Value;

    // ============================================================
    // 1. OBSŁUGA DICTIONARYARRAY (KOMPRESJA SŁOWNIKOWA)
    // ============================================================
    if (array is DictionaryArray dictArray)
    {
        // Pobierz słownik (unikalne wartości)
        var dictionary = dictArray.Dictionary;
        
        // Pobierz tablicę indeksów
        var indices = dictArray.Indices;
        
        // Odczytaj indeks dla danego wiersza (różne typy liczbowe)
        int dictIndex = 0;
        
        if (indices is Int8Array int8Indices)
            dictIndex = int8Indices.GetValue(index) ?? 0;
        else if (indices is Int16Array int16Indices)
            dictIndex = int16Indices.GetValue(index) ?? 0;
        else if (indices is Int32Array int32Indices)
            dictIndex = int32Indices.GetValue(index) ?? 0;
        else if (indices is Int64Array int64Indices)
            dictIndex = (int)(int64Indices.GetValue(index) ?? 0);
        else if (indices is UInt8Array uint8Indices)
            dictIndex = (int)(uint8Indices.GetValue(index) ?? 0);
        else if (indices is UInt16Array uint16Indices)
            dictIndex = (int)(uint16Indices.GetValue(index) ?? 0);
        else if (indices is UInt32Array uint32Indices)
            dictIndex = (int)(uint32Indices.GetValue(index) ?? 0);
        else if (indices is UInt64Array uint64Indices)
            dictIndex = (int)(uint64Indices.GetValue(index) ?? 0);
        else
            return null; // Nieznany typ indeksów
        
        // Rekurencyjnie pobierz wartość ze słownika
        return GetValueFromArray(dictionary, dictIndex);
    }

    // ============================================================
    // 2. OBSŁUGA POZOSTAŁYCH TYPÓW ARROW
    // ============================================================
    return array switch
    {
        // Typy logiczne i liczbowe
        BooleanArray boolArray => boolArray.GetValue(index),
        Int8Array sbyteArray => sbyteArray.GetValue(index),
        Int16Array shortArray => shortArray.GetValue(index),
        Int32Array intArray => intArray.GetValue(index),
        Int64Array longArray => longArray.GetValue(index),
        UInt8Array byteArray => byteArray.GetValue(index),
        UInt16Array ushortArray => ushortArray.GetValue(index),
        UInt32Array uintArray => uintArray.GetValue(index),
        UInt64Array ulongArray => ulongArray.GetValue(index),
        FloatArray floatArray => floatArray.GetValue(index),
        DoubleArray doubleArray => doubleArray.GetValue(index),
        HalfFloatArray halfFloatArray => halfFloatArray.GetValue(index),
        
        // Typy tekstowe
        StringArray stringArray => stringArray.GetString(index),
        LargeStringArray largeStringArray => largeStringArray.GetString(index),
        
        // Typy daty i czasu
        Date32Array date32Array => date32Array.GetValue(index),
        Date64Array date64Array => date64Array.GetValue(index),
        TimestampArray timestampArray => timestampArray.GetValue(index),
        Time32Array time32Array => time32Array.GetValue(index),
        Time64Array time64Array => time64Array.GetValue(index),
        
        // Typy dziesiętne
        Decimal128Array decimal128Array => decimal128Array.GetValue(index),
        Decimal256Array decimal256Array => decimal256Array.GetValue(index),
        
        // Typy binarne
        BinaryArray binaryArray => binaryArray.GetBytes(index).ToArray(),
        LargeBinaryArray largeBinaryArray => largeBinaryArray.GetBytes(index).ToArray(),
        FixedSizeBinaryArray fixedBinaryArray => fixedBinaryArray.GetBytes(index).ToArray(),
        
        // Typy list
        ListArray listArray => GetListValue(listArray, index),
        LargeListArray largeListArray => GetLargeListValue(largeListArray, index),
        FixedSizeListArray fixedSizeListArray => GetFixedSizeListValue(fixedSizeListArray, index),
        
        // Typy strukturalne
        StructArray structArray => GetStructValue(structArray, index),
        
        // Typy map
        MapArray mapArray => GetMapValue(mapArray, index),
        
        // Domyślnie - nieznany typ
        _ => null
    };
}

/// <summary>
/// Pomocnicza metoda dla ListArray
/// </summary>
private object GetListValue(ListArray array, int index)
{
    var values = array.Values;
    var offsets = array.Offsets;
    
    int start = offsets.GetValue(index) ?? 0;
    int end = offsets.GetValue(index + 1) ?? 0;
    int length = end - start;
    
    var result = new object[length];
    for (int i = 0; i < length; i++)
    {
        result[i] = GetValueFromArray(values, start + i);
    }
    return result;
}

/// <summary>
/// Pomocnicza metoda dla LargeListArray
/// </summary>
private object GetLargeListValue(LargeListArray array, int index)
{
    var values = array.Values;
    var offsets = array.Offsets;
    
    long start = offsets.GetValue(index) ?? 0;
    long end = offsets.GetValue(index + 1) ?? 0;
    int length = (int)(end - start);
    
    var result = new object[length];
    for (int i = 0; i < length; i++)
    {
        result[i] = GetValueFromArray(values, (int)(start + i));
    }
    return result;
}

/// <summary>
/// Pomocnicza metoda dla FixedSizeListArray
/// </summary>
private object GetFixedSizeListValue(FixedSizeListArray array, int index)
{
    var values = array.Values;
    int listSize = array.ListSize;
    int start = index * listSize;
    
    var result = new object[listSize];
    for (int i = 0; i < listSize; i++)
    {
        result[i] = GetValueFromArray(values, start + i);
    }
    return result;
}

/// <summary>
/// Pomocnicza metoda dla StructArray
/// </summary>
private object GetStructValue(StructArray array, int index)
{
    var fields = array.Fields;
    var result = new Dictionary<string, object>();
    
    for (int i = 0; i < fields.Count; i++)
    {
        var field = fields[i];
        var fieldName = array.Schema.FieldsList[i].Name;
        result[fieldName] = GetValueFromArray(field, index);
    }
    return result;
}

/// <summary>
/// Pomocnicza metoda dla MapArray
/// </summary>
private object GetMapValue(MapArray array, int index)
{
    var keys = array.Keys;
    var items = array.Items;
    var offsets = array.Offsets;
    
    int start = offsets.GetValue(index) ?? 0;
    int end = offsets.GetValue(index + 1) ?? 0;
    int length = end - start;
    
    var result = new Dictionary<object, object>();
    for (int i = 0; i < length; i++)
    {
        var key = GetValueFromArray(keys, start + i);
        var value = GetValueFromArray(items, start + i);
        result[key] = value;
    }
    return result;
}