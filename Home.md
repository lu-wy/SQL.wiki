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

    // Metoda do pobierania WSZYSTKICH workspace'ów z paginacją
    public async Task<List<Workspace>> GetAllWorkspacesAsync()
    {
        var allWorkspaces = new List<Workspace>();
        var pageSize = 100; // Maksymalny rozmiar strony
        var skipCount = 0;

        Console.WriteLine("=== Pobieranie workspace'ów z paginacją ===");

        while (true)
        {
            try
            {
                Console.WriteLine($"Pobieranie strony: skip={skipCount}, top={pageSize}");

                // Pobierz stronę workspace'ów
                var workspacePage = await _graphClient.Places
                    .GraphWorkspace
                    .GetAsync(requestConfiguration =>
                    {
                        requestConfiguration.QueryParameters.Top = pageSize;
                        requestConfiguration.QueryParameters.Skip = skipCount;
                        // Opcjonalnie: wybierz tylko potrzebne pola
                        requestConfiguration.QueryParameters.Select = new[] { 
                            "id", 
                            "displayName", 
                            "emailAddress",
                            "capacity",
                            "building",
                            "floorNumber"
                        };
                    });

                // Sprawdź czy są jakieś wyniki
                if (workspacePage?.Value == null || !workspacePage.Value.Any())
                {
                    Console.WriteLine("Brak kolejnych workspace'ów - koniec.");
                    break;
                }

                var count = workspacePage.Value.Count;
                allWorkspaces.AddRange(workspacePage.Value);
                Console.WriteLine($"Pobrano {count} workspace'ów (łącznie: {allWorkspaces.Count})");

                // Jeśli pobrano mniej niż pageSize, to znaczy że to ostatnia strona
                if (count < pageSize)
                {
                    Console.WriteLine($"Ostatnia strona - pobrano tylko {count} z {pageSize}.");
                    break;
                }

                // Przygotuj się do pobrania następnej strony
                skipCount += pageSize;
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Błąd podczas pobierania strony: {ex.Message}");
                break;
            }
        }

        Console.WriteLine($"\n=== ŁĄCZNIE pobrano {allWorkspaces.Count} workspace'ów ===");
        return allWorkspaces;
    }

    // Dodatkowo - metoda która pokazuje szczegóły błędów
    public async Task<List<Workspace>> GetWorkspacesWithErrorDetailsAsync()
    {
        try
        {
            Console.WriteLine("Próba pobrania workspace'ów bez paginacji...");
            var workspaces = await _graphClient.Places.GraphWorkspace.GetAsync();
            
            if (workspaces?.Value != null)
            {
                Console.WriteLine($"Znaleziono {workspaces.Value.Count} workspace'ów");
                return workspaces.Value.ToList();
            }
            
            Console.WriteLine("Brak workspace'ów");
            return new List<Workspace>();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd: {ex.Message}");
            if (ex.InnerException != null)
            {
                Console.WriteLine($"Wewnętrzny błąd: {ex.InnerException.Message}");
            }
            throw;
        }
    }
}