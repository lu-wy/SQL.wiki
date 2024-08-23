public async Task<IEnumerable<object>> FetchDataAsync()
{
    int pageSize = 100000; // Rozmiar mniejszych porcji
    int millionRecordSize = 1000000; // Rozmiar większych porcji (1 milion)
    var results = new List<object>();
    var tasks = new List<Task<IEnumerable<object>>>();
    int startRecord = 0;
    
    // Tworzymy zadania dla każdej porcji 1 miliona rekordów
    while (true)
    {
        var millionBatchTask = ProcessMillionBatchAsync(startRecord, millionRecordSize, pageSize);
        tasks.Add(millionBatchTask);
        
        startRecord += millionRecordSize;

        // Oczekuj na zakończenie zadań, gdy osiągniemy limit
        if (tasks.Count >= 10) // Ograniczamy liczbę równoległych zadań
        {
            var completedBatches = await Task.WhenAll(tasks);
            foreach (var batch in completedBatches)
            {
                results.AddRange(batch);
            }
            tasks.Clear(); // Opróżniamy listę zadań po zakończeniu
        }

        // Zakładamy, że metoda ProcessMillionBatchAsync zwróci pustą listę, gdy nie ma więcej danych
        if (millionBatchTask.Result.Count() == 0)
        {
            break;
        }
    }

    // Czekamy na zakończenie pozostałych zadań
    if (tasks.Count > 0)
    {
        var remainingBatches = await Task.WhenAll(tasks);
        foreach (var batch in remainingBatches)
        {
            results.AddRange(batch);
        }
    }

    return results;
}

private async Task<IEnumerable<object>> ProcessMillionBatchAsync(int startRecord, int millionRecordSize, int pageSize)
{
    return await Task.Run(async () =>
    {
        var millionBatchResults = new List<object>();
        bool hasMoreData = false;

        for (int i = startRecord; i < startRecord + millionRecordSize; i += pageSize)
        {
            var batch = await tempTableRowsValuesQueryable
                .Skip(i)
                .Take(pageSize)
                .ToListAsync();
            
            if (batch.Count > 0)
            {
                millionBatchResults.AddRange(batch);
                hasMoreData = true;
            }
            else
            {
                // Jeśli otrzymaliśmy pustą partię, to koniec danych
                break;
            }
        }

        return millionBatchResults.AsEnumerable();
    });
}
