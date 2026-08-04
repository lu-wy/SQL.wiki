var roomList = await graphClient.Places[roomListId]
    .GraphRoomList
    .GetAsync(requestConfiguration =>
    {
        requestConfiguration.QueryParameters.Expand = new string[] { "rooms" };
    });

var rooms = roomList?.Rooms; // Kolekcja obiektów Room