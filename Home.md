using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc.Controllers;
using System.Linq;
using System.Threading.Tasks;

public class RateLimitMiddleware
{
    private readonly RequestDelegate _next;

    public RateLimitMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task Invoke(HttpContext context)
    {
        var endpoint = context.GetEndpoint();
        if (endpoint != null)
        {
            var actionDescriptor = endpoint.Metadata.GetMetadata<ControllerActionDescriptor>();
            if (actionDescriptor != null)
            {
                var hasRateLimitAttribute = actionDescriptor
                    .MethodInfo
                    .GetCustomAttributes(typeof(RateLimitAttribute), true)
                    .Any();

                if (!hasRateLimitAttribute)
                {
                    context.Response.StatusCode = 400; // Bad Request
                    await context.Response.WriteAsync("RateLimit attribute is required for this action.");
                    return;
                }
            }
        }

        await _next(context);
    }
}
