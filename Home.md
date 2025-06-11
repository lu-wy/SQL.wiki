using Azure.Identity;
using Azure.Storage.Queues;

public async Task Run()
{
    // Dane z rejestracji aplikacji
    string tenantId = "twoj-tenant-id"; // ID katalogu Azure AD
    string clientId = "twój-app-id";    // Application (Client) ID
    string clientSecret = "twój-secret"; 

    // Utwórz ClientSecretCredential
    var credential = new ClientSecretCredential(
        tenantId, 
        clientId, 
        clientSecret
    );

    // Połącz się z kolejką używając Azure AD
    var queueClient = new QueueClient(
        new Uri("https://twojekonto.queue.core.windows.net/twojakolejka"),
        credential
    );

    // Przykład: Odczyt wiadomości
    var messages = await queueClient.ReceiveMessagesAsync(maxMessages: 10);
    foreach (var message in messages.Value)
    {
        Console.WriteLine($"Message: {message.MessageText}");
    }
}