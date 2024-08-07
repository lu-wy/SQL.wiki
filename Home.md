// Utwórz nowy obiekt typu CustomObject
    var customObject = new CustomObject();

    // Skopiuj właściwości z oryginalnego obiektu do CustomObject
    foreach (PropertyInfo prop in obj.GetType().GetProperties())
    {
        var value = prop.GetValue(obj);
        var propName = prop.Name;

        // Ustaw wartość właściwości na podstawie nazwy
        var customProp = customObject.GetType().GetProperty(propName);
        if (customProp != null && customProp.CanWrite)
        {
            customProp.SetValue(customObject, value);
        }
    }

    // Dodaj dodatkową właściwość string
    customObject.ExtraString = extraString;

    // Dodaj obiekt do nowej listy
    newList.Add(customObject);