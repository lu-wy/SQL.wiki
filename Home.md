RateLimitService.cs:
csharp
Copy code
using System;
using System.Collections.Concurrent;

public interface IRateLimitService
{
    bool TryAcquireAccess(string controllerActionKey);
}

public class RateLimitService : IRateLimitService
{
    private readonly ConcurrentDictionary<string, DateTime> _lastRequestTimes = new ConcurrentDictionary<string, DateTime>();
    private readonly int _intervalInSeconds = 60; // Domyślny interwał w sekundach

    public bool TryAcquireAccess(string controllerActionKey)
    {
        var now = DateTime.UtcNow;

        // Sprawdź czas ostatniego żądania dla danego controllerActionKey
        if (_lastRequestTimes.TryGetValue(controllerActionKey, out var lastRequestTime))
        {
            var timeSinceLastRequest = now - lastRequestTime;

            // Jeśli czas od ostatniego żądania jest mniejszy niż interwał, nie udzielaj dostępu
            if (timeSinceLastRequest < TimeSpan.FromSeconds(_intervalInSeconds))
            {
                return false;
            }
        }

        // Zapisz czas aktualnego żądania
        _lastRequestTimes[controllerActionKey] = now;
        return true;
    }
}
RateLimitAttribute.cs:
csharp
Copy code
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.Extensions.DependencyInjection;
using System;

[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public class RateLimitAttribute : ActionFilterAttribute
{
    private readonly IRateLimitService _rateLimitService;
    private readonly string _controllerActionKey;

    public RateLimitAttribute(string controllerName, string actionName)
    {
        _rateLimitService = GetRateLimitService();
        _controllerActionKey = $"{controllerName}_{actionName}";
    }

    public override void OnActionExecuting(ActionExecutingContext context)
    {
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

    private IRateLimitService GetRateLimitService()
    {
        var serviceProvider = new ServiceCollection()
            .AddSingleton<IRateLimitService, RateLimitService>()
            .BuildServiceProvider();

        return serviceProvider.GetRequiredService<IRateLimitService>();
    }
}
MyController.cs (przykładowy kontroler):
csharp
Copy code
using Microsoft.AspNetCore.Mvc;

[Route("api/[controller]")]
[ApiController]
public class MyController : ControllerBase
{
    private readonly string _controllerName = nameof(MyController);

    [HttpGet]
    [RateLimit(nameof(MyController), nameof(Get))] // Nazwa kontrolera i akcji
    public IActionResult Get()
    {
        return Ok("This is a rate limited endpoint.");
    }
}
Program.cs (ASP.NET Core 6):
csharp
Copy code
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;

var builder = WebApplication.CreateBuilder(args);

// Rejestracja serwisu RateLimitService jako singleton
builder.Services.AddSingleton<IRateLimitService, RateLimitService>();

var app = builder.Build();

app.MapGet("/", () => "Hello World");

app.MapControllers();

app.Run();