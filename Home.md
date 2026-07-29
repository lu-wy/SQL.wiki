using System.Text.Json;
using System.Net.Http.Headers;

public class GraphRoomService
{
    private readonly HttpClient _httpClient;
    private readonly string _accessToken;

    public GraphRoomService(string tenantId, string clientId, string clientSecret)
    {
        _httpClient = new HttpClient();
        _accessToken = GetAccessToken(tenantId, clientId, clientSecret).GetAwaiter().GetResult();
        _httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", _accessToken);
        _httpClient.BaseAddress = new Uri("https://graph.microsoft.com/v1.0/");
    }

    private async Task<string> GetAccessToken(string tenantId, string clientId, string clientSecret)
    {
        using var client = new HttpClient();
        var tokenEndpoint = $"https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token";
        
        var parameters = new List<KeyValuePair<string, string>>
        {
            new("client_id", clientId),
            new("client_secret", clientSecret),
            new("scope", "https://graph.microsoft.com/.default"),
            new("grant_type", "client_credentials")
        };

        var response = await client.PostAsync(tokenEndpoint, new FormUrlEncodedContent(parameters));
        var json = await response.Content.ReadAsStringAsync();
        
        using var doc = JsonDocument.Parse(json);
        var root = doc.RootElement;
        return root.GetProperty("access_token").GetString();
    }

    // To zawsze działa - odpowiednik GetRoomLists()
    public async Task<List<Room>> GetRoomListsAsync()
    {
        try
        {
            var response = await _httpClient.GetAsync("places?$filter=isRoom eq true");
            response.EnsureSuccessStatusCode();
            
            var json = await response.Content.ReadAsStringAsync();
            using var doc = JsonDocument.Parse(json);
            var root = doc.RootElement;
            var value = root.GetProperty("value");
            
            var rooms = new List<Room>();
            foreach (var item in value.EnumerateArray())
            {
                var room = new Room
                {
                    Id = item.GetProperty("id").GetString(),
                    DisplayName = item.GetProperty("displayName").GetString(),
                    EmailAddress = item.GetProperty("emailAddress").GetString()
                };
                rooms.Add(room);
            }
            
            return rooms;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd: {ex.Message}");
            throw;
        }
    }
}