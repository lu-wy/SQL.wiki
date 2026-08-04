 private readonly GraphServiceClient _graphClient;

    public GraphRoomService(string tenantId, string clientId, string clientSecret)
    {
        var clientSecretCredential = new ClientSecretCredential(
            tenantId,
            clientId,
            clientSecret
        );

        _graphClient = new GraphServiceClient(clientSecretCredential);
    }

    // Odpowiednik GetRoomLists() z EWS - zwraca LISTY pokoi (grupy)
    public async Task<List<RoomList>> GetRoomListsAsync()
    {
        try
        {
            // To jest odpowiednik EWS GetRoomLists()
            // Zwraca listy pokoi (np. "Budynek 1", "Budynek 2")
            var roomLists = await _graphClient.Places
                .GraphRoomList
                .GetAsync();

            if (roomLists?.Value != null)
            {
                return roomLists.Value.ToList();
            }

            return new List<RoomList>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania list pokoi: {ex.Message}");
            throw;
        }
    }