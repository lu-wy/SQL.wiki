using Microsoft.Graph;
using Microsoft.Graph.Models;
using Azure.Identity;

public class GraphRoomService
{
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

    // Tylko to co potrzebujesz - odpowiednik GetRoomLists()
    public async Task<List<Room>> GetRoomListsAsync()
    {
        try
        {
            var rooms = new List<Room>();
            
            // Pobieranie wszystkich pokoi
            var roomList = await _graphClient.Places
                .GetAsync(requestConfiguration =>
                {
                    requestConfiguration.QueryParameters.Filter = "isRoom eq true";
                });

            if (roomList?.Value != null)
            {
                foreach (var place in roomList.Value)
                {
                    if (place is Room room)
                    {
                        rooms.Add(room);
                    }
                }
            }

            return rooms;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania listy pokoi: {ex.Message}");
            throw;
        }
    }
}