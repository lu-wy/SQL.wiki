using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;
using System.Collections.Concurrent;

namespace MyProject.Filters
{
    public class RateLimitAttribute : ActionFilterAttribute
    {
        private static readonly ConcurrentDictionary<string, DateTime> UserRequests = new ConcurrentDictionary<string, DateTime>();
        private readonly int _intervalInMinutes;

        public RateLimitAttribute(int intervalInMinutes)
        {
            _intervalInMinutes = intervalInMinutes;
        }

        public override void OnActionExecuting(ActionExecutingContext context)
        {
            var userIp = context.HttpContext.Connection.RemoteIpAddress.ToString();
            var now = DateTime.UtcNow;

            if (UserRequests.TryGetValue(userIp, out var lastRequestTime))
            {
                var timeSinceLastRequest = now - lastRequestTime;

                if (timeSinceLastRequest < TimeSpan.FromMinutes(_intervalInMinutes))
                {
                    context.Result = new ContentResult
                    {
                        StatusCode = 429,
                        Content = "Too many requests. Please try again later."
                    };
                    return;
                }
            }

            UserRequests[userIp] = now;
            base.OnActionExecuting(context);
        }
    }
}
