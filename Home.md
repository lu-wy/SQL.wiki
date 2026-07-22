if (array is DictionaryArray dictArray)
    {
        // Pobierz słownik (unikalne wartości)
        var dictionary = dictArray.Dictionary;
        
        // Pobierz indeks dla danego wiersza
        var indices = dictArray.Indices;
        
        // Pobierz wartość ze słownika używając indeksu
        int dictIndex = 0;
        
        // Indeksy mogą być różnych typów (Int8, Int16, Int32)
        if (indices is Int8Array int8Indices)
            dictIndex = int8Indices.GetValue(index) ?? 0;
        else if (indices is Int16Array int16Indices)
            dictIndex = int16Indices.GetValue(index) ?? 0;
        else if (indices is Int32Array int32Indices)
            dictIndex = int32Indices.GetValue(index) ?? 0;
        else if (indices is Int64Array int64Indices)
            dictIndex = (int)(int64Indices.GetValue(index) ?? 0);
        else
            return null;
        
        // Pobierz wartość ze słownika
        return GetValueFromArray(dictionary, dictIndex);
    }