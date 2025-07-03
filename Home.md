public class ApiDataProvider : IDataProvider
    {
        public string ProviderType => "API";
        
        public async Task<string> GetDataAsync(string url)
        {
            using (var client = new HttpClient())
            {
                // Dodanie nagłówków jeśli potrzebne
                client.DefaultRequestHeaders.Accept.Clear();
                client.DefaultRequestHeaders.Accept.Add(
                    new System.Net.Http.Headers.MediaTypeWithQualityHeaderValue("application/json"));
                
                var response = await client.GetAsync(url);
                response.EnsureSuccessStatusCode();
                
                return await response.Content.ReadAsStringAsync();
            }
        }

public class DaxDataProvider : IDataProvider
    {
        public string ProviderType => "DAX";
        
        public async Task<string> GetDataAsync(string daxQuery)
        {
            // Symulacja wykonania zapytania DAX - w rzeczywistości połączenie z Analysis Services
            await Task.Delay(100); // Symulacja opóźnienia
            
            // Tutaj powinna być prawdziwa implementacja wykonująca zapytanie DAX
            // np. przy użyciu ADOMD.NET
            
            return $"Result for DAX query: {daxQuery}";
        }
    }

using System.Data.SqlClient;
using System.Threading.Tasks;

namespace DataComparisonTests.Providers
{
    public class DbDataProvider : IDataProvider
    {
        public string ProviderType => "DB";
        
        public async Task<string> GetDataAsync(string sqlQuery)
        {
            // NAJPROSTSZA MOŻLIWA IMPLEMENTACJA
            using (var connection = new SqlConnection("twój_connection_string"))
            using (var cmd = new SqlCommand(sqlQuery, connection))
            {
                await connection.OpenAsync();
                var result = await cmd.ExecuteScalarAsync();
                return result?.ToString() ?? string.Empty;
            }
        }
    }
}
