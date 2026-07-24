using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using Apache.Arrow;
using Apache.Arrow.Ipc;
using Apache.Arrow.Compression;
using Microsoft.Identity.Client;

public class PowerBIDaxService
{
    private readonly HttpClient _httpClient = new();
    private readonly IConfidentialClientApplication _app;
    private readonly string _workspaceId;
    private readonly string _datasetId;
    private readonly string[] _scopes = { "https://analysis.windows.net/powerbi/api/.default" };

    public PowerBIDaxService(string clientId, string clientSecret, string tenantId, 
                             string workspaceId, string datasetId)
    {
        _workspaceId = workspaceId;
        _datasetId = datasetId;
        _app = ConfidentialClientApplicationBuilder
            .Create(clientId)
            .WithClientSecret(clientSecret)
            .WithAuthority(AzureCloudInstance.AzurePublic, tenantId)
            .Build();
    }

    private async Task<string> GetTokenAsync()
    {
        var result = await _app.AcquireTokenForClient(_scopes).ExecuteAsync();
        return result.AccessToken;
    }

    private async Task<Stream> ExecuteDaxQueryAsync(string daxQuery)
    {
        var token = await GetTokenAsync();
        var url = $"https://api.powerbi.com/v1.0/myorg/groups/{_workspaceId}/datasets/{_datasetId}/executeDaxQueries";

        using var request = new HttpRequestMessage(HttpMethod.Post, url);
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);

        var body = new { query = daxQuery };
        request.Content = new StringContent(
            JsonSerializer.Serialize(body), 
            Encoding.UTF8, 
            "application/json"
        );

        var response = await _httpClient.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
        response.EnsureSuccessStatusCode();

        return await response.Content.ReadAsStreamAsync();
    }

    private List<T> ConvertArrowToList<T>(Stream arrowStream) where T : new()
    {
        var result = new List<T>();
        var properties = typeof(T).GetProperties();
        bool isFirstBatch = true;

        using var reader = new ArrowStreamReader(arrowStream, new CompressionCodecFactory());

        while (true)
        {
            var batch = reader.ReadNextRecordBatch();
            if (batch == null) break;

            var arrays = batch.Arrays.ToList();
            var columnCount = batch.Schema.FieldsList.Count;

            // Dla pierwszej partii - dodaj nagłówki jako pierwszy element
            if (isFirstBatch)
            {
                var headers = new List<object>();
                foreach (var field in batch.Schema.FieldsList)
                {
                    headers.Add(field.Name);
                }
                
                // Rzutuj headers na T i dodaj jako pierwszy element
                result.Add((T)(object)headers);
                isFirstBatch = false;
            }

            // Dodaj wiersze z danymi
            for (int rowIndex = 0; rowIndex < batch.Length; rowIndex++)
            {
                var obj = new T();

                for (int colIndex = 0; colIndex < columnCount && colIndex < properties.Length; colIndex++)
                {
                    var value = GetValueFromArray(arrays[colIndex], rowIndex);
                    if (value == DBNull.Value || value == null) continue;

                    var prop = properties[colIndex];
                    if (prop.CanWrite)
                    {
                        try
                        {
                            prop.SetValue(obj, Convert.ChangeType(value, prop.PropertyType));
                        }
                        catch { }
                    }
                }

                result.Add(obj);
            }
        }

        return result;
    }

    public async Task<List<T>> GetDataAsync<T>(string daxQuery) where T : new()
    {
        var stream = await ExecuteDaxQueryAsync(daxQuery);
        return ConvertArrowToList<T>(stream);
    }

    private object GetValueFromArray(IArrowArray array, int index)
    {
        if (array.IsNull(index))
            return DBNull.Value;

        if (array is DictionaryArray dictArray)
        {
            var dictionary = dictArray.Dictionary;
            var indices = dictArray.Indices;
            
            int dictIndex = 0;
            if (indices is Int8Array a1) dictIndex = a1.GetValue(index) ?? 0;
            else if (indices is Int16Array a2) dictIndex = a2.GetValue(index) ?? 0;
            else if (indices is Int32Array a3) dictIndex = a3.GetValue(index) ?? 0;
            else if (indices is Int64Array a4) dictIndex = (int)(a4.GetValue(index) ?? 0);
            else if (indices is UInt8Array a5) dictIndex = (int)(a5.GetValue(index) ?? 0);
            else if (indices is UInt16Array a6) dictIndex = (int)(a6.GetValue(index) ?? 0);
            else if (indices is UInt32Array a7) dictIndex = (int)(a7.GetValue(index) ?? 0);
            else if (indices is UInt64Array a8) dictIndex = (int)(a8.GetValue(index) ?? 0);
            else return null;
            
            return GetValueFromArray(dictionary, dictIndex);
        }

        return array switch
        {
            BooleanArray a => a.GetValue(index),
            Int8Array a => a.GetValue(index),
            Int16Array a => a.GetValue(index),
            Int32Array a => a.GetValue(index),
            Int64Array a => a.GetValue(index),
            UInt8Array a => a.GetValue(index),
            UInt16Array a => a.GetValue(index),
            UInt32Array a => a.GetValue(index),
            UInt64Array a => a.GetValue(index),
            FloatArray a => a.GetValue(index),
            DoubleArray a => a.GetValue(index),
            StringArray a => a.GetString(index),
            Date32Array a => a.GetValue(index),
            Date64Array a => a.GetValue(index),
            TimestampArray a => a.GetValue(index),
            Decimal128Array a => a.GetValue(index),
            Decimal256Array a => a.GetValue(index),
            BinaryArray a => a.GetBytes(index).ToArray(),
            FixedSizeBinaryArray a => a.GetBytes(index).ToArray(),
            _ => null
        };
    }
}