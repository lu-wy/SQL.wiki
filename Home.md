using System;
using System.Collections.Concurrent;

public interface IRateLimitService
{
    bool TryAcquireAccess(string controllerActionKey);
    void SetCustomInterval(string controllerActionKey, int intervalInSeconds);
}

public class RateLimitService : IRateLimitService
{
    private readonly ConcurrentDictionary<string, DateTime> _lastRequestTimes = new ConcurrentDictionary<string, DateTime>();
    private readonly ConcurrentDictionary<string, int> _customIntervals = new ConcurrentDictionary<string, int>();
    private readonly int _defaultIntervalInSeconds = 60; // Domyślny interwał w sekundach

    // Metoda sprawdzająca dostęp na podstawie interwału
    public bool TryAcquireAccess(string controllerActionKey)
    {
        var now = DateTime.UtcNow;
        var intervalInSeconds = _customIntervals.TryGetValue(controllerActionKey, out var customInterval)
            ? customInterval
            : _defaultIntervalInSeconds;

        // Sprawdź czas ostatniego żądania dla danego controllerActionKey
        if (_lastRequestTimes.TryGetValue(controllerActionKey, out var lastRequestTime))
        {
            var timeSinceLastRequest = now - lastRequestTime;

            // Jeśli czas od ostatniego żądania jest mniejszy niż interwał, nie udzielaj dostępu
            if (timeSinceLastRequest < TimeSpan.FromSeconds(intervalInSeconds))
            {
                return false;
            }
        }

        // Zapisz czas aktualnego żądania
        _lastRequestTimes[controllerActionKey] = now;
        return true;
    }

    // Metoda ustawiająca niestandardowy interwał dla określonego klucza akcji kontrolera
    public void SetCustomInterval(string controllerActionKey, int intervalInSeconds)
    {
        if (intervalInSeconds <= 0)
        {
            throw new ArgumentException("Interval must be greater than zero.", nameof(intervalInSeconds));
        }

        _customIntervals[controllerActionKey] = intervalInSeconds;
    }
}
Aktualizacja RateLimitAttribute
Musimy teraz zmodyfikować RateLimitAttribute, aby używać tej funkcjonalności:

csharp
Copy code
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.Extensions.DependencyInjection;

[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public class RateLimitAttribute : ActionFilterAttribute
{
    private IRateLimitService _rateLimitService;
    private readonly string _controllerActionKey;
    private readonly int? _customIntervalInSeconds;

    public RateLimitAttribute(string controllerName, string actionName, int? customIntervalInSeconds = null)
    {
        _controllerActionKey = $"{controllerName}_{actionName}";
        _customIntervalInSeconds = customIntervalInSeconds;
    }

    public override void OnActionExecuting(ActionExecutingContext context)
    {
        _rateLimitService = context.HttpContext.RequestServices.GetRequiredService<IRateLimitService>();

        if (_customIntervalInSeconds.HasValue)
        {
            _rateLimitService.SetCustomInterval(_controllerActionKey, _customIntervalInSeconds.Value);
        }

        if (!_rateLimitService.TryAcquireAccess(_controllerActionKey))
        {
            context.Result = new ContentResult
            {
                StatusCode = 429,
                Content = "Too many requests. Please try again later."
            };
            return;
        }

        base.OnActionExecuting(context);
    }
}
Użycie w Kontrolerze
Możesz teraz używać tego atrybutu w kontrolerze i ustawiać niestandardowe interwały dla każdej akcji:

csharp
Copy code
using Microsoft.AspNetCore.Mvc;

[Route("api/[controller]")]
[ApiController]
public class MyController : ControllerBase
{
    [HttpGet]
    [RateLimit(nameof(MyController), nameof(Get), customIntervalInSeconds: 120)] // Ustawienie niestandardowego interwału na 120 sekund
    public IActionResult Get()
    {
        return Ok("This is a rate limited endpoint.");
    }

    [HttpPost]
    [RateLimit(nameof(MyController), nameof(Post), customIntervalInSeconds: 300)] // Ustawienie niestandardowego interwału na 300 sekund
    public IActionResult Post()
    {
        return Ok("This is another rate limited endpoint.");
    }
}
Rejestracja Serwisu w Program.cs
Na koniec, zarejestruj RateLimitService jako singleton w kontenerze DI:

csharp
Copy code
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Rejestracja serwisu RateLimitService jako singleton
builder.Services.AddSingleton<IRateLimitService, RateLimitService>();

builder.Services.AddControllers();

var app = builder.Build();

app.UseRouting();

app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers();
});

app.Run();