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

    // Odpowiednik GetRoomLists() dla Graph 6.2
    public async Task<List<Room>> GetRoomListsAsync()
    {
        try
        {
            var rooms = new List<Room>();
            
            // W Graph 6.2 Places nie ma bezpośrednio GetAsync
            // Trzeba użyć innego podejścia
            var roomList = await _graphClient.Admin
                .People
                .FindRooms
                .GetAsync();

            if (roomList?.Value != null)
            {
                foreach (var room in roomList.Value)
                {
                    if (room is Room roomObj)
                    {
                        rooms.Add(roomObj);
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