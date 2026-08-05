public async Task<List<Workspace>> GetWorkspacesFromListWithExpandAsync(string roomListEmail)
{
    try
    {
        // To spowoduje zapytanie: GET /places/{email}?$expand=workspaces
        var roomList = await _graphClient.Places[roomListEmail]
            .GraphRoomList
            .GetAsync(requestConfiguration =>
            {
                requestConfiguration.QueryParameters.Expand = new string[] { "workspaces" };
            });

        return roomList?.Workspaces?.ToList() ?? new List<Workspace>();
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Błąd: {ex.Message}");
        throw;
    }
}