var grouped = y.Result.GroupBy(d => d.PackageId).ToList();

// Lista, która będzie przechowywać finalne grupy paczek
var finalGroups = new List<List<IGrouping<int, YourDataType>>>();

// Tymczasowa lista dla aktualnej grupy paczek i licznik rekordów
var currentGroup = new List<IGrouping<int, YourDataType>>();
int currentCount = 0;

foreach (var package in grouped)
{
    // Sprawdzamy czy dodanie kolejnej paczki nie przekroczy limitu
    if (currentCount + package.Count() > 100000)
    {
        // Jeśli przekracza, dodajemy obecną grupę do finalnych grup
        finalGroups.Add(currentGroup);
        // Rozpoczynamy nową grupę
        currentGroup = new List<IGrouping<int, YourDataType>>();
        currentCount = 0;
    }
    
    // Dodajemy paczkę do obecnej grupy
    currentGroup.Add(package);
    currentCount += package.Count();
}

// Dodajemy ostatnią grupę, jeśli nie jest pusta
if (currentGroup.Any())
{
    finalGroups.Add(currentGroup);
}

// Teraz finalGroups zawiera listę grup paczek, gdzie każda grupa ma ≤100000 rekordów