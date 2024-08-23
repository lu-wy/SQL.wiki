int pageSize = 1000;
var results = new ConcurrentBag<object>();
bool hasMoreData = true;

Parallel.For(0, int.MaxValue, new ParallelOptions { MaxDegreeOfParallelism = Environment.ProcessorCount }, (pageNumber, state) =>
{
    // Pobieranie danych w partiach
    var batch = tempTableRowsValuesQueryable
        .Skip(pageNumber * pageSize)
        .Take(pageSize)
        .ToList();

    // Sprawdzanie, czy otrzymano jakiekolwiek dane
    if (batch.Count == 0)
    {
        // Jeśli partia jest pusta, zatrzymaj przetwarzanie
        state.Break();
        hasMoreData = false;
    }
    else
    {
        // Dodawanie przetworzonych danych do kolekcji
        foreach (var item in batch)
        {
            results.Add(item);
        }
    }
});
