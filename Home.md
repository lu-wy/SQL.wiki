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

    // Odpowiednik GetRoomLists() - zgodnie z dokumentacją
    public async Task<List<Room>> GetRoomListsAsync()
    {
        try
        {
            // To jest dokładnie to co w dokumentacji:
            // var result = await graphClient.Places.GraphRoom.GetAsync();
            var roomList = await _graphClient.Places
                .GraphRoom
                .GetAsync();

            if (roomList?.Value != null)
            {
                return roomList.Value.ToList();
            }

            return new List<Room>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania listy pokoi: {ex.Message}");
            throw;
        }
    }

    // Jeśli chcesz pobrać room lists (grupy pokoi)
    public async Task<List<RoomList>> GetRoomListsGroupsAsync()
    {
        try
        {
            // var result = await graphClient.Places.GraphRoomList.GetAsync();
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

    // Jeśli chcesz pobrać workspace (jeśli masz)
    public async Task<List<Workspace>> GetWorkspacesAsync()
    {
        try
        {
            // var result = await graphClient.Places.GraphWorkspace.GetAsync();
            var workspaces = await _graphClient.Places
                .GraphWorkspace
                .GetAsync();

            if (workspaces?.Value != null)
            {
                return workspaces.Value.ToList();
            }

            return new List<Workspace>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania workspace: {ex.Message}");
            throw;
        }
    }
}