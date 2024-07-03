using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;
using System.Collections.Concurrent;

namespace MyProject.Filters
{
    public class RateLimitAttribute : ActionFilterAttribute
    {
        private static readonly ConcurrentDictionary<string, DateTime> LastRequestTimes = new ConcurrentDictionary<string, DateTime>();
        private readonly int _intervalInSeconds;

        public RateLimitAttribute(int intervalInSeconds)
        {
            _intervalInSeconds = intervalInSeconds;
        }

        public override void OnActionExecuting(ActionExecutingContext context)
        {
            var controllerActionKey = $"{context.Controller.GetType().FullName}_{context.ActionDescriptor.DisplayName}";
            var now = DateTime.UtcNow;

            if (LastRequestTimes.TryGetValue(controllerActionKey, out var lastRequestTime))
            {
                var timeSinceLastRequest = now - lastRequestTime;

                if (timeSinceLastRequest < TimeSpan.FromSeconds(_intervalInSeconds))
                {
                    context.Result = new ContentResult
                    {
                        StatusCode = 429,
                        Content = "Too many requests. Please try again later."
                    };
                    return;
                }
            }

            LastRequestTimes[controllerActionKey] = now;
            base.OnActionExecuting(context);
        }
    }
}
