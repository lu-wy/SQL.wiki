public async Task<IEnumerable<object>> FetchDataAsync()
{
    int pageSize = 1000;
    int pageNumber = 0;
    var results = new List<object>();
    var maxConcurrentTasks = 10; // Maksymalna liczba równoległych zadań
    var semaphore = new SemaphoreSlim(maxConcurrentTasks);

    while (true)
    {
        await semaphore.WaitAsync(); // Oczekuj na dostęp do semafora

        var currentPage = pageNumber;

        // Tworzenie zadania
        var batchTask = Task.Run(async () =>
        {
            try
            {
                return await tempTableRowsValuesQueryable
                    .Skip(currentPage * pageSize)
                    .Take(pageSize)
                    .ToListAsync();
            }
            finally
            {
                semaphore.Release(); // Uwalnia semafor po zakończeniu zadania
            }
        });

        var currentBatch = await batchTask;

        // Sprawdzamy, czy obecna strona ma dane
        if (currentBatch.Count == 0)
        {
            break;
        }

        results.AddRange(currentBatch);
        pageNumber++;

        // Jeśli liczba równoległych zadań osiągnęła limit, czekamy na ich zakończenie
        if (pageNumber % maxConcurrentTasks == 0)
        {
            await Task.WhenAll(tasks);
            tasks.Clear();
        }
    }

    return results;
}
