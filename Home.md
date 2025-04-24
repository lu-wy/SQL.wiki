using System;
using System.IO;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;

public class D365DataImporter
{
    private readonly string _baseUrl;
    private readonly string _authToken;

    public D365DataImporter(string baseUrl, string authToken)
    {
        _baseUrl = baseUrl.TrimEnd('/');
        _authToken = authToken;
    }

    public async Task ExecuteFullImportProcess(string projectName, string entityName, string csvFilePath)
    {
        try
        {
            // 1. Dodaj encję do projektu (jeśli nie istnieje)
            await AddEntityToProject(projectName, entityName, sequence: 1);

            // 2. Prześlij plik CSV
            await UploadCsvFile(projectName, entityName, csvFilePath);

            // 3. Uruchom import
            var executionId = await ExecuteProject(projectName);

            Console.WriteLine($"Import rozpoczęty. ID wykonania: {executionId}");

            // 4. (Opcjonalnie) Sprawdź status
            await CheckExecutionStatus(executionId);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd podczas importu: {ex.Message}");
            throw;
        }
    }

    private async Task AddEntityToProject(string projectName, string entityName, int sequence)
{
    using (var client = CreateHttpClient())
    {
        // Poprawiony endpoint zgodny z dokumentacją D365FO
        var endpoint = $"data/DataManagementDefinitionGroups/Microsoft.Dynamics.DataEntities.AddEntitiesToDefinitionGroup";
        
        var requestBody = new
        {
            definitionGroupName = projectName,
            entities = new[] 
            {
                new 
                {
                    entityName = entityName,
                    executionSequence = sequence
                }
            }
        };

        var response = await client.PostAsJsonAsync(endpoint, requestBody);
        
        if (!response.IsSuccessStatusCode)
        {
            var errorContent = await response.Content.ReadAsStringAsync();
            throw new Exception($"Błąd podczas dodawania encji: {response.StatusCode} - {errorContent}");
        }

        Console.WriteLine($"Pomyślnie dodano encję {entityName} do projektu {projectName}");
    }
}

    private async Task UploadCsvFile(string projectName, string entityName, string filePath)
    {
        using (var client = CreateHttpClient())
        {
            // Utwórz sesję uploadu
            var uploadResponse = await client.PostAsync(
                $"data/DataProjects('{projectName}')/CreateUploadSession", 
                null);
            
            uploadResponse.EnsureSuccessStatusCode();
            
            var sessionInfo = await uploadResponse.Content.ReadAsAsync<dynamic>();
            string uploadUrl = sessionInfo.UploadUrl;

            // Wyślij plik
            using (var fileContent = new StreamContent(File.OpenRead(filePath)))
            {
                fileContent.Headers.ContentType = new MediaTypeHeaderValue("text/csv");
                var uploadFileResponse = await client.PostAsync(uploadUrl, fileContent);
                uploadFileResponse.EnsureSuccessStatusCode();
            }

            // Powiąż plik z encją
            var bindRequest = new
            {
                DefinitionGroup = projectName,
                EntityName = entityName,
                FileName = Path.GetFileName(filePath)
            };

            var bindResponse = await client.PostAsJsonAsync("data/DataProjectFiles", bindRequest);
            bindResponse.EnsureSuccessStatusCode();
            
            Console.WriteLine($"Przesłano plik {Path.GetFileName(filePath)} dla encji {entityName}");
        }
    }

    private async Task<string> ExecuteProject(string projectName)
    {
        using (var client = CreateHttpClient())
        {
            var execution = new
            {
                DefinitionGroup = projectName,
                ExecutionId = "",
                SetBasedStatus = 0
            };

            var response = await client.PostAsJsonAsync("api/connector/enqueue", execution);
            response.EnsureSuccessStatusCode();
            
            var result = await response.Content.ReadAsAsync<dynamic>();
            return result.ExecutionId;
        }
    }

    private async Task CheckExecutionStatus(string executionId)
    {
        using (var client = CreateHttpClient())
        {
            var response = await client.GetAsync(
                $"data/DMFExecutionHistories?$filter=ExecutionId eq '{executionId}'");
            
            response.EnsureSuccessStatusCode();
            
            var result = await response.Content.ReadAsAsync<dynamic>();
            Console.WriteLine($"Status wykonania {executionId}: {JsonConvert.SerializeObject(result, Formatting.Indented)}");
        }
    }

    private HttpClient CreateHttpClient()
    {
        var client = new HttpClient
        {
            BaseAddress = new Uri(_baseUrl)
        };
        
        client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", _authToken);
        client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
        
        return client;
    }
}