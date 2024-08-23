public async Task<IEnumerable<object>> FetchDataAsync()
{
    int pageSize = 1000;
    int pageNumber = 0;
    var results = new List<object>();
    var tasks = new List<Task<List<object>>>();
    var maxConcurrentTasks = 10; // Maksymalna liczba równoległych zadań
    var semaphore = new SemaphoreSlim(maxConcurrentTasks);

    while (true)
    {
        await semaphore.WaitAsync(); // Oczekuj na dostęp do semafora

        var batchTask = Task.Run(async () =>
        {
            try
            {
                return await tempTableRowsValuesQueryable
                    .Skip(pageNumber * pageSize)
                    .Take(pageSize)
                    .ToListAsync();
            }
            finally
            {
                semaphore.Release(); // Uwalnia semafor po zakończeniu zadania
            }
        });

        tasks.Add(batchTask);

        if (tasks.Count >= maxConcurrentTasks)
        {
            var completedBatches = await Task.WhenAll(tasks);
            results.AddRange(completedBatches.SelectMany(batch => batch));
            tasks.Clear();
        }

        // Pobieramy wyniki aktualnego zapytania
        var currentBatch = await batchTask;

        if (currentBatch.Count == 0)
        {
            break;
        }

        results.AddRange(currentBatch);
        pageNumber++;
    }

    // Czekamy na zakończenie pozostałych zadań
    if (tasks.Any())
    {
        var remainingBatches = await Task.WhenAll(tasks);
        results.AddRange(remainingBatches.SelectMany(batch => batch));
    }

    return results;
}
