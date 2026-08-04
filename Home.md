public async Task<List<Room>> GetAllRoomsAsync()
{
    var allRooms = new List<Room>();
    var pageSize = 100; // Maksymalny rozmiar strony
    var skipCount = 0;

    while (true)
    {
        // Pobiera stronę wyników
        var roomPage = await _graphClient.Places
            .GraphRoom
            .GetAsync(requestConfiguration =>
            {
                requestConfiguration.QueryParameters.Top = pageSize;
                requestConfiguration.QueryParameters.Skip = skipCount;
            });

        // Jeśli nie ma wyników, kończymy pętlę
        if (roomPage?.Value == null || !roomPage.Value.Any())
        {
            break;
        }

        allRooms.AddRange(roomPage.Value);
        Console.WriteLine($"Pobrano {roomPage.Value.Count} pokoi.");

        // Jeśli otrzymaliśmy mniej niż `pageSize`, to dotarliśmy do końca
        if (roomPage.Value.Count < pageSize)
        {
            break;
        }

        // Przechodzimy do następnej strony
        skipCount += pageSize;
    }

    Console.WriteLine($"Pobrano łącznie {allRooms.Count} pokoi.");
    return allRooms;
}