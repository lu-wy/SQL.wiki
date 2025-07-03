using System.Threading.Tasks;

namespace DataComparisonTests
{
    /// <summary>
    /// Interfejs dostawcy danych do testów porównawczych
    /// </summary>
    public interface IDataProvider
    {
        /// <summary>
        /// Pobiera dane asynchronicznie na podstawie zapytania
        /// </summary>
        /// <param name="query">Zapytanie specyficzne dla danego providera</param>
        /// <returns>Dane w postaci stringa</returns>
        Task<string> GetDataAsync(string query);
        
        /// <summary>
        /// Typ providera (np. "API", "DB", "DAX")
        /// </summary>
        string ProviderType { get; }
    }
}