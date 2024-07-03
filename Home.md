using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;
using System.Collections.Concurrent;
using System.Reflection;

[AttributeUsage(AttributeTargets.Method)]
public class RateLimitAttribute : ActionFilterAttribute
{
    public RateLimitAttribute(int intervalInMinutes, string rateLimitServiceTypeName)
    {
        IntervalInMinutes = intervalInMinutes;
        RateLimitServiceTypeName = rateLimitServiceTypeName;
    }

    public int IntervalInMinutes { get; }
    public string RateLimitServiceTypeName { get; }

    public override void OnActionExecuting(ActionExecutingContext context)
    {
        var serviceType = Type.GetType(RateLimitServiceTypeName);
        if (serviceType == null || !typeof(IRateLimitService).IsAssignableFrom(serviceType))
        {
            throw new InvalidOperationException($"Invalid RateLimitServiceTypeName '{RateLimitServiceTypeName}'.");
        }

        var serviceInstance = (IRateLimitService)context.HttpContext.RequestServices.GetService(serviceType);
        if (serviceInstance == null)
        {
            throw new InvalidOperationException($"Failed to resolve service '{RateLimitServiceTypeName}'.");
        }

        var userIdentifier = GetUserIdentifier(context.HttpContext);
        if (!serviceInstance.IsAllowed(userIdentifier, IntervalInMinutes))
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

    private string GetUserIdentifier(HttpContext context)
    {
        // Here you can customize how you identify the user,
        // such as using IP address, user ID, etc.
        return context.Connection.RemoteIpAddress.ToString();
    }
}




Krok 1: Definicja Atrybutu RateLimit
Najpierw zdefiniujmy atrybut RateLimit, który będzie przyjmował parametr czasowy (na przykład w minutach) jako limit czasowy dla danej akcji.

csharp
Copy code
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;
using System.Collections.Concurrent;

namespace MyProject.Filters
{
    public class RateLimitAttribute : ActionFilterAttribute
    {
        private readonly int _intervalInMinutes;
        private readonly IRateLimitService _rateLimitService;

        public RateLimitAttribute(int intervalInMinutes, IRateLimitService rateLimitService)
        {
            _intervalInMinutes = intervalInMinutes;
            _rateLimitService = rateLimitService;
        }

        public override void OnActionExecuting(ActionExecutingContext context)
        {
            var controllerName = context.RouteData.Values["controller"].ToString();
            var actionName = context.RouteData.Values["action"].ToString();
            var key = $"{controllerName}-{actionName}";

            var now = DateTime.UtcNow;

            if (_rateLimitService.IsRateLimited(key, now, _intervalInMinutes))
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
}
Krok 2: Interfejs IRateLimitService
Następnie zdefiniujmy interfejs IRateLimitService, który będzie odpowiedzialny za sprawdzanie limitów czasowych dla poszczególnych kontrolerów lub akcji.

csharp
Copy code
public interface IRateLimitService
{
    bool IsRateLimited(string key, DateTime currentTime, int intervalInMinutes);
}
Krok 3: Implementacja RateLimitService
Teraz zaimplementujmy serwis RateLimitService, który będzie przechowywał informacje o czasach ostatnich żądań i będzie sprawdzał limity czasowe.

csharp
Copy code
public class RateLimitService : IRateLimitService
{
    private static readonly ConcurrentDictionary<string, DateTime> LastRequestTimes = new ConcurrentDictionary<string, DateTime>();

    public bool IsRateLimited(string key, DateTime currentTime, int intervalInMinutes)
    {
        if (LastRequestTimes.TryGetValue(key, out var lastRequestTime))
        {
            var timeSinceLastRequest = currentTime - lastRequestTime;
            if (timeSinceLastRequest < TimeSpan.FromMinutes(intervalInMinutes))
            {
                return true; // Limit przekroczony
            }
        }

        LastRequestTimes[key] = currentTime;
        return false; // Można kontynuować
    }
}
Krok 4: Użycie Atrybutu w Kontrolerze
Następnie użyjmy atrybutu RateLimit w konkretnym kontrolerze lub akcji, podając odpowiedni limit czasowy jako parametr.

csharp
Copy code
[Route("api/[controller]")]
[ApiController]
public class MyController : ControllerBase
{
    private readonly IRateLimitService _rateLimitService;

    public MyController(IRateLimitService rateLimitService)
    {
        _rateLimitService = rateLimitService;
    }

    [HttpGet]
    [RateLimit(1, typeof(RateLimitService))]  // Ograniczenie do jednego żądania na minutę
    public IActionResult Get()
    {
        return Ok("This is a rate-limited endpoint.");
    }
}
Krok 5: Rejestracja w Startup.cs
W pliku Startup.cs zarejestrujemy RateLimitService jako singleton, aby gwarantować współdzielenie tego samego serwisu między różnymi atrybutami RateLimit.

csharp
Copy code
public void ConfigureServices(IServiceCollection services)
{
    // Rejestracja serwisu RateLimitService jako singleton
    services.AddSingleton<IRateLimitService, RateLimitService>();

    services.AddControllers();
    // Inne konfiguracje...
}