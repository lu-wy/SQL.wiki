using Azure.Storage.Queues;
using Azure.Storage.Queues.Models;

public class AzureQueueReader
{
    private readonly string _connectionString;
    private readonly string _queueName;

    public AzureQueueReader(string connectionString, string queueName)
    {
        _connectionString = connectionString;
        _queueName = queueName;
    }

    public async Task<string> ReadMessageAsync()
    {
        // Utwórz klienta kolejki
        QueueClient queueClient = new QueueClient(_connectionString, _queueName);

        // Sprawdź, czy kolejka istnieje
        await queueClient.CreateIfNotExistsAsync();

        // Odczytaj wiadomość (bez usuwania jej z kolejki)
        QueueMessage[] messages = await queueClient.ReceiveMessagesAsync(maxMessages: 1);

        if (messages.Length > 0)
        {
            return messages[0].MessageText;
        }

        return null; // Brak wiadomości w kolejce
    }

    public async Task<string> ReadAndDeleteMessageAsync()
    {
        // Utwórz klienta kolejki
        QueueClient queueClient = new QueueClient(_connectionString, _queueName);

        // Sprawdź, czy kolejka istnieje
        await queueClient.CreateIfNotExistsAsync();

        // Odczytaj i usuń wiadomość z kolejki
        QueueMessage[] messages = await queueClient.ReceiveMessagesAsync(maxMessages: 1);

        if (messages.Length > 0)
        {
            var message = messages[0];
            await queueClient.DeleteMessageAsync(message.MessageId, message.PopReceipt);
            return message.MessageText;
        }

        return null; // Brak wiadomości w kolejce
    }

    public async Task<int> GetMessageCountAsync()
    {
        QueueClient queueClient = new QueueClient(_connectionString, _queueName);
        QueueProperties properties = await queueClient.GetPropertiesAsync();
        return properties.ApproximateMessagesCount;
    }
}

----

// Przykładowe użycie
string connectionString = "DefaultEndpointsProtocol=https;AccountName=twojekonto;AccountKey=twójklucz;EndpointSuffix=core.windows.net";
string queueName = "twojakolejka";

var queueReader = new AzureQueueReader(connectionString, queueName);

// Odczyt wiadomości (bez usuwania)
string message = await queueReader.ReadMessageAsync();
if (message != null)
{
    Console.WriteLine($"Otrzymano wiadomość: {message}");
}
else
{
    Console.WriteLine("Brak wiadomości w kolejce");
}

// Odczyt i usunięcie wiadomości
string messageToProcess = await queueReader.ReadAndDeleteMessageAsync();
if (messageToProcess != null)
{
    Console.WriteLine($"Przetwarzam wiadomość: {messageToProcess}");
    // Tutaj przetwarzanie wiadomości
}

// Sprawdzenie liczby wiadomości
int messageCount = await queueReader.GetMessageCountAsync();
Console.WriteLine($"Liczba wiadomości w kolejce: {messageCount}");