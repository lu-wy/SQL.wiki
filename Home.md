// Krok 1: Wyodrębnij wartości ExtraString
        var extraStringsA = new HashSet<string>(listA.Select(item => (string)((IDictionary<string, object>)item)["ExtraString"]));
        var extraStringsB = new HashSet<string>(listB.Select(item => (string)((IDictionary<string, object>)item)["ExtraString"]));

        // Krok 2: Znajdź wspólne wartości ExtraString
        var commonExtraStrings = extraStringsA.Intersect(extraStringsB);

        // Krok 3: Znajdź obiekty z wspólnymi wartościami
        var commonInA = listA.Where(item => commonExtraStrings.Contains((string)((IDictionary<string, object>)item)["ExtraString"])).ToList();
        var commonInB = listB.Where(item => commonExtraStrings.Contains((string)((IDictionary<string, object>)item)["ExtraString"])).ToList();
