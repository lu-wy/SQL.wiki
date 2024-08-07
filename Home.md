  for (int i = 0; i < listOfObjects.Count; i++)
        {
            var obj = listOfObjects[i];
            var extraString = listOfStrings[i];

            // Utwórz dynamiczny obiekt
            dynamic expando = new ExpandoObject();
            var expandoDict = (IDictionary<string, object>)expando;

            // Skopiuj wszystkie właściwości z oryginalnego obiektu
            foreach (PropertyInfo prop in obj.GetType().GetProperties())
            {
                expandoDict[prop.Name] = prop.GetValue(obj);
            }

            // Dodaj dodatkową właściwość string
            expandoDict["ExtraString"] = extraString;

            // Dodaj dynamiczny obiekt do nowej listy
            newList.Add(expando);
        }