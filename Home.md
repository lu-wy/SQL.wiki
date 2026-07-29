using Microsoft.Graph;
using Microsoft.Graph.Auth;
using Microsoft.Graph.Models;
using Azure.Identity;

public class GraphRoomService
{
    private readonly GraphServiceClient _graphClient;
    private readonly string _tenantId;
    private readonly string _clientId;
    private readonly string _clientSecret;

    public GraphRoomService(string tenantId, string clientId, string clientSecret)
    {
        _tenantId = tenantId;
        _clientId = clientId;
        _clientSecret = clientSecret;

        // Tworzenie klienta Graph z użyciem Client Credentials Flow
        var options = new ClientSecretCredentialOptions
        {
            AuthorityHost = AzureAuthorityHosts.AzurePublicCloud,
        };

        var clientSecretCredential = new ClientSecretCredential(
            _tenantId,
            _clientId,
            _clientSecret,
            options
        );

        _graphClient = new GraphServiceClient(clientSecretCredential);
    }

    // Pobieranie list pokoi (odpowiednik GetRoomLists())
    public async Task<List<Room>> GetRoomListsAsync()
    {
        try
        {
            var rooms = new List<Room>();
            
            // Pobieranie wszystkich pokoi z katalogu
            var roomList = await _graphClient.Places
                .GetAsync(requestConfiguration =>
                {
                    requestConfiguration.QueryParameters.Filter = "isRoom eq true";
                    requestConfiguration.QueryParameters.Select = new[] { "id", "displayName", "emailAddress", "address", "geoCoordinates" };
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

    // Alternatywnie - pobieranie konkretnej listy pokoi
    public async Task<List<Room>> GetRoomsFromRoomListAsync(string roomListId)
    {
        try
        {
            var rooms = await _graphClient.Places[roomListId].GraphRoomList
                .Rooms
                .GetAsync();

            return rooms?.Value ?? new List<Room>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania pokoi z listy: {ex.Message}");
            throw;
        }
    }

    // Pobieranie kalendarzy pokoi (odpowiednik znalezienia kalendarza)
    public async Task<Calendar> GetRoomCalendarAsync(string roomEmail)
    {
        try
        {
            // Najpierw znajdujemy użytkownika/pokój po adresie email
            var user = await _graphClient.Users[roomEmail]
                .GetAsync();

            if (user == null)
            {
                throw new Exception($"Nie znaleziono pokoju o adresie: {roomEmail}");
            }

            // Pobieramy kalendarz pokoju
            var calendar = await _graphClient.Users[roomEmail]
                .Calendar
                .GetAsync();

            return calendar;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania kalendarza pokoju: {ex.Message}");
            throw;
        }
    }

    // Pobieranie wydarzeń w kalendarzu pokoju
    public async Task<List<Event>> GetRoomEventsAsync(string roomEmail, DateTime startDateTime, DateTime endDateTime)
    {
        try
        {
            var events = await _graphClient.Users[roomEmail]
                .Calendar
                .Events
                .GetAsync(requestConfiguration =>
                {
                    requestConfiguration.QueryParameters.StartDateTime = startDateTime.ToString("o");
                    requestConfiguration.QueryParameters.EndDateTime = endDateTime.ToString("o");
                    requestConfiguration.QueryParameters.Select = new[] { "subject", "start", "end", "organizer", "attendees" };
                    requestConfiguration.QueryParameters.Orderby = new[] { "start/dateTime" };
                });

            return events?.Value ?? new List<Event>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd pobierania wydarzeń: {ex.Message}");
            throw;
        }
    }

    // Tworzenie nowego spotkania w pokoju
    public async Task<Event> CreateRoomEventAsync(string roomEmail, Event newEvent)
    {
        try
        {
            var createdEvent = await _graphClient.Users[roomEmail]
                .Calendar
                .Events
                .PostAsync(newEvent);

            return createdEvent;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd tworzenia wydarzenia: {ex.Message}");
            throw;
        }
    }
}