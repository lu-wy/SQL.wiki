// Przykład użycia
class Program
{
    static async Task Main(string[] args)
    {
        try
        {
            // 1. Zainicjuj serwis z danymi logowania
            var service = new PowerBIDaxQueryService(
                clientId: "TWÓJ_CLIENT_ID",
                clientSecret: "TWÓJ_CLIENT_SECRET",
                tenantId: "TWÓJ_TENANT_ID",
                workspaceId: "TWOJE_WORKSPACE_ID",  // GUID
                datasetId: "TWOJE_DATASET_ID"       // GUID
            );

            // 2. Przygotuj zapytanie DAX
            var daxQuery = @"
                EVALUATE
                SUMMARIZE(
                    'Sales',
                    'Product'[Category],
                    'Sales'[Year],
                    'Sales'[Amount]
                )";

            // 3. Wykonaj zapytanie i pobierz DataTable
            var resultTable = await service.ExecuteDaxQueryAsync(daxQuery);

            // 4. Wyświetl wyniki
            Console.WriteLine($"Liczba wierszy: {resultTable.Rows.Count}");
            Console.WriteLine($"Liczba kolumn: {resultTable.Columns.Count}");
            
            foreach (DataColumn col in resultTable.Columns)
            {
                Console.Write($"{col.ColumnName}\t");
            }
            Console.WriteLine();
            
            foreach (DataRow row in resultTable.Rows)
            {
                foreach (var item in row.ItemArray)
                {
                    Console.Write($"{item}\t");
                }
                Console.WriteLine();
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd: {ex.Message}");
        }
    }
}