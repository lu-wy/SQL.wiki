var wszystkieWiadomosci = new List<Message>();

// 1. Pobierz pierwszą stronę z expand (bez filtra daty)
var initialPage = await _graphClient.Users["jakis_mail"]
    .Messages
    .GetAsync(requestConfiguration =>
    {
        // TYLKO rozszerzenie o event - BEZ filtra daty
        requestConfiguration.QueryParameters.Expand = new[] { 
            "microsoft.graph.eventMessage/event" 
        };
        
        // Opcjonalnie: sortowanie od najnowszych
        requestConfiguration.QueryParameters.Orderby = new[] { 
            "receivedDateTime desc" 
        };
        
        // Opcjonalnie: ile na stronę (max 1000)
        requestConfiguration.QueryParameters.Top = 100;
    });

// 2. Utwórz PageIterator
var pageIterator = PageIterator<Message, MessageCollectionResponse>
    .CreatePageIterator(
        _graphClient,
        initialPage,
        (message) =>
        {
            // Dodaj do listy
            wszystkieWiadomosci.Add(message);
            
            // Sprawdź, czy to EventMessage (JAKIKOLWIEK typ)
            if (message is EventMessage eventMsg)
            {
                // Masz dostęp do eventu
                var ev = eventMsg.Event;
                
                if (ev != null)
                {
                    Console.WriteLine($"[EVENT] {message.Subject}");
                    Console.WriteLine($"  Typ: {eventMsg.GetType().Name}");
                    Console.WriteLine($"  Event ID: {ev.Id}");
                    Console.WriteLine($"  Start: {ev.Start?.DateTime}");
                    Console.WriteLine($"  Organizator: {ev.Organizer?.EmailAddress?.Name}");
                }
                else
                {
                    Console.WriteLine($"[EVENT BEZ EVENTU?] {message.Subject}");
                }
            }
            else
            {
                // Zwykła wiadomość
                Console.WriteLine($"[ZWYKŁA] {message.Subject}");
            }
            
            return true; // kontynuuj pobieranie
        }
    );

// 3. Wykonaj iterację - pobierze WSZYSTKIE strony
await pageIterator.IterateAsync();

// 4. Podsumowanie
Console.WriteLine($"\nPobrano {wszystkieWiadomosci.Count} wiadomości");

// Policz eventMessages
var eventMessages = wszystkieWiadomosci.OfType<EventMessage>().ToList();
Console.WriteLine($"W tym {eventMessages.Count} wiadomości związanych z wydarzeniami");