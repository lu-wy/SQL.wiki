using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.DependencyInjection;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHostedService<QueueListenerService>();
builder.Services.AddSingleton<AzureQueueService>();
builder.Services.AddSingleton<BlobStorageService>();

var host = builder.Build();
host.Run();