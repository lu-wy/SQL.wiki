using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.DependencyInjection;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHostedService<QueueListenerService>();
builder.Services.AddSingleton<AzureQueueService>();
builder.Services.AddSingleton<BlobStorageService>();

var host = builder.Build();
host.Run();


public class QueueListenerService(
    AzureQueueService queueService, 
    ILogger<QueueListenerService> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var message = await queueService.GetMessageAsync();
            if (message != null)
            {
                logger.LogInformation($"Processing message: {message}");
                // Tutaj obsłuż wiadomość (np. zapisz do bazy)
                await queueService.DeleteMessageAsync(message);
            }
            await Task.Delay(1000, stoppingToken); // Ogranicz polling
        }
    }
}