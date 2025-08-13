var grupowaniePoPackageTypeIPotemPoId = mojaLista
    .GroupBy(x => x.PackageType)  // 1. Grupujemy po typie paczki
    .Select(grupaPackageType => new
    {
        PackageType = grupaPackageType.Key,  // Typ paczki (np. "A", "B", "C")
        GrupyPoId = grupaPackageType         // 2. Wewnątrz każdego typu paczki grupujemy po Id
            .GroupBy(x => x.Id)
            .Select(grupaId => new
            {
                Id = grupaId.Key,            // Id grupy (np. 1, 2, 3)
                Elementy = grupaId.ToList()  // Lista obiektów w danej grupie Id
            })
            .ToList()
    })
    .ToList();