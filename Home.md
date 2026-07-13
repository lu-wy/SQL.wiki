using System.Data;
using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using Microsoft.Identity.Client;
using Apache.Arrow;
using Apache.Arrow.Ipc;

public class PowerBIDaxQueryService
{
    private readonly HttpClient _httpClient;
    private readonly string _clientId;
    private readonly string _clientSecret;
    private readonly string _tenantId;
    private readonly string _workspaceId;
    private readonly string _datasetId;
    private readonly string[] _scopes = { "https://analysis.windows.net/powerbi/api/.default" };
    private readonly IConfidentialClientApplication _app;

    public PowerBIDaxQueryService(string clientId, string clientSecret, string tenantId, string workspaceId, string datasetId)
    {
        _clientId = clientId;
        _clientSecret = clientSecret;
        _tenantId = tenantId;
        _workspaceId = workspaceId;
        _datasetId = datasetId;
        _httpClient = new HttpClient();
        
        _app = ConfidentialClientApplicationBuilder
            .Create(_clientId)
            .WithClientSecret(_clientSecret)
            .WithAuthority(AzureCloudInstance.AzurePublic, _tenantId)
            .Build();
    }

    private async Task<string> GetAccessTokenAsync()
    {
        var result = await _app.AcquireTokenForClient(_scopes).ExecuteAsync();
        return result.AccessToken;
    }

    /// <summary>
    /// Wykonuje zapytanie DAX i zwraca wynik jako DataTable
    /// </summary>
    public async Task<DataTable> ExecuteDaxQueryAsync(string daxQuery)
    {
        try
        {
            var token = await GetAccessTokenAsync();
            var url = $"https://api.powerbi.com/v1.0/myorg/groups/{_workspaceId}/datasets/{_datasetId}/executeDaxQueries";

            using var request = new HttpRequestMessage(HttpMethod.Post, url);
            request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);

            var body = new { query = daxQuery };
            request.Content = new StringContent(JsonSerializer.Serialize(body), Encoding.UTF8, "application/json");

            var response = await _httpClient.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
            response.EnsureSuccessStatusCode();

            // Odczyt odpowiedzi w formacie Arrow
            using var stream = await response.Content.ReadAsStreamAsync();
            using var reader = new ArrowStreamReader(stream);

            // Konwersja do DataTable
            return ConvertArrowToDataTable(reader);
        }
        catch (Exception ex)
        {
            throw new Exception($"Błąd podczas wykonywania zapytania DAX: {ex.Message}", ex);
        }
    }

    /// <summary>
    /// Konwertuje strumień Arrow do DataTable
    /// </summary>
    private DataTable ConvertArrowToDataTable(ArrowStreamReader reader)
    {
        var dataTable = new DataTable();
        bool isFirstBatch = true;

        while (true)
        {
            var batch = reader.ReadNextRecordBatch();
            if (batch == null) break;

            // Dla pierwszej partii - tworzymy strukturę tabeli
            if (isFirstBatch)
            {
                foreach (var field in batch.Schema.Fields)
                {
                    var columnType = ConvertArrowTypeToNetType(field.DataType);
                    dataTable.Columns.Add(field.Name, columnType);
                }
                isFirstBatch = false;
            }

            // Dodajemy wiersze
            for (int rowIndex = 0; rowIndex < batch.Length; rowIndex++)
            {
                var row = dataTable.NewRow();
                for (int colIndex = 0; colIndex < batch.Schema.Fields.Count; colIndex++)
                {
                    var array = batch.Arrays[colIndex];
                    var value = array.GetValue(rowIndex);
                    row[colIndex] = value ?? DBNull.Value;
                }
                dataTable.Rows.Add(row);
            }
        }

        return dataTable;
    }

    /// <summary>
    /// Mapuje typy Arrow na typy .NET
    /// </summary>
    private Type ConvertArrowTypeToNetType(Apache.Arrow.Types.ArrowType arrowType)
    {
        return arrowType.TypeId switch
        {
            Apache.Arrow.Types.ArrowTypeId.Boolean => typeof(bool),
            Apache.Arrow.Types.ArrowTypeId.Int8 => typeof(sbyte),
            Apache.Arrow.Types.ArrowTypeId.Int16 => typeof(short),
            Apache.Arrow.Types.ArrowTypeId.Int32 => typeof(int),
            Apache.Arrow.Types.ArrowTypeId.Int64 => typeof(long),
            Apache.Arrow.Types.ArrowTypeId.UInt8 => typeof(byte),
            Apache.Arrow.Types.ArrowTypeId.UInt16 => typeof(ushort),
            Apache.Arrow.Types.ArrowTypeId.UInt32 => typeof(uint),
            Apache.Arrow.Types.ArrowTypeId.UInt64 => typeof(ulong),
            Apache.Arrow.Types.ArrowTypeId.Float => typeof(float),
            Apache.Arrow.Types.ArrowTypeId.Double => typeof(double),
            Apache.Arrow.Types.ArrowTypeId.String => typeof(string),
            Apache.Arrow.Types.ArrowTypeId.Date32 => typeof(DateTime),
            Apache.Arrow.Types.ArrowTypeId.Date64 => typeof(DateTime),
            Apache.Arrow.Types.ArrowTypeId.Timestamp => typeof(DateTime),
            Apache.Arrow.Types.ArrowTypeId.Decimal128 => typeof(decimal),
            Apache.Arrow.Types.ArrowTypeId.Decimal256 => typeof(decimal),
            Apache.Arrow.Types.ArrowTypeId.Null => typeof(object),
            _ => typeof(object)
        };
    }

    /// <summary>
    /// Metoda pomocnicza do pobierania wartości z Array
    /// </summary>
    private object GetValueFromArray(IArrowArray array, int index)
    {
        return array switch
        {
            Apache.Arrow.Arrays.BooleanArray boolArray => boolArray.GetValue(index),
            Apache.Arrow.Arrays.Int8Array sbyteArray => sbyteArray.GetValue(index),
            Apache.Arrow.Arrays.Int16Array shortArray => shortArray.GetValue(index),
            Apache.Arrow.Arrays.Int32Array intArray => intArray.GetValue(index),
            Apache.Arrow.Arrays.Int64Array longArray => longArray.GetValue(index),
            Apache.Arrow.Arrays.UInt8Array byteArray => byteArray.GetValue(index),
            Apache.Arrow.Arrays.UInt16Array ushortArray => ushortArray.GetValue(index),
            Apache.Arrow.Arrays.UInt32Array uintArray => uintArray.GetValue(index),
            Apache.Arrow.Arrays.UInt64Array ulongArray => ulongArray.GetValue(index),
            Apache.Arrow.Arrays.FloatArray floatArray => floatArray.GetValue(index),
            Apache.Arrow.Arrays.DoubleArray doubleArray => doubleArray.GetValue(index),
            Apache.Arrow.Arrays.StringArray stringArray => stringArray.GetString(index),
            Apache.Arrow.Arrays.Date32Array date32Array => date32Array.GetValue(index),
            Apache.Arrow.Arrays.Date64Array date64Array => date64Array.GetValue(index),
            Apache.Arrow.Arrays.TimestampArray timestampArray => timestampArray.GetValue(index),
            Apache.Arrow.Arrays.Decimal128Array decimal128Array => decimal128Array.GetValue(index),
            Apache.Arrow.Arrays.Decimal256Array decimal256Array => decimal256Array.GetValue(index),
            _ => null
        };
    }
}