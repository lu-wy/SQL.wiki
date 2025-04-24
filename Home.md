/// <summary>
/// Klasa odpowiedzi zawierająca informacje o Blob Storage
/// </summary>
public class BlobInfoResponse
{
    public string BlobId { get; set; }
    public string BlobUrl { get; set; }
    
    public BlobInfoResponse(string blobId, string blobUrl)
    {
        BlobId = blobId;
        BlobUrl = blobUrl;
    }
}

/// <summary>
/// Pobiera URL do zapisu pakietu danych w Azure Blob Storage
/// </summary>
/// <param name="uniqueFileName">Unikalna nazwa pliku (zalecane użycie GUID)</param>
/// <returns>Obiekt BlobInfoResponse zawierający BlobId i BlobUrl</returns>
public async Task<BlobInfoResponse> GetAzureWriteUrlAsync(string uniqueFileName)
{
    var endpoint = $"{_baseUrl}/data/DataManagementDefinitionGroups/Microsoft.Dynamics.DataEntities.GetAzureWriteUrl";
    
    var requestBody = new { uniqueFileName };
    var requestContent = new StringContent(
        JsonConvert.SerializeObject(requestBody), 
        Encoding.UTF8, 
        "application/json");

    var response = await _httpClient.PostAsync(endpoint, requestContent);
    response.EnsureSuccessStatusCode();

    var responseJson = await response.Content.ReadAsStringAsync();
    var result = JsonConvert.DeserializeObject<ODataResponse<string>>(responseJson);
    var blobInfo = JsonConvert.DeserializeObject<BlobInfo>(result.Value);
    
    return new BlobInfoResponse(blobInfo.BlobId, blobInfo.BlobUrl);
}