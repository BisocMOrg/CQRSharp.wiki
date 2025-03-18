## Getting Started

To begin using CQRSharp, you have to install two packages:

1. **Install the Primary Package**: Add the CQRSharp NuGet package to your project.
```
dotnet add package CQRSharp
```

2. **Install the Generators Package**: Add the CQRSharp.Generators NuGet package to your project.
```
dotnet add package CQRSharp.Generators
```

Starting from version 2.2, CQRSharp requires the presence of the Generators package. CQRSharp.Generators is a set of Roslyn generators that perform handler, notification and pipeline mapping 
on compile-time, to facilitate AoT support and reduce the overhead of reflection.

---

## Initialization

Below is an example initialization of the CQRS system. For more options, advise the IntelliSense suggestions, as the library features rich XML documentation.

```csharp
                //Add CQRSharp to the services, scanning the current assembly for handlers and attributes
                services.AddCqrs(options =>
                {
                    //Synchronous run mode so we can observe results directly
                    options.RunMode = RunMode.Sync;

                })
                .AddRateLimiting(options =>
                {
                    //Rate limiting
                    options.MaxTokens = 5;
                    options.ReplenishRatePerSecond = 1;
                    options.Scope = RateLimitScope.Global;
                })
                .AddTimeoutBehavior(o =>
                {
                    //Global timeouts for commands.
                    o.Timeout = TimeSpan.FromSeconds(10);
                })
                .AddResilienceBehavior(o =>
                {
                    //Maximum number of retries
                    o.MaxRetries = 1;
                });
                
                //Register custom context factory. Make sure this happens AFTER AddCqrs, so we override the default context factory.
                services.AddTransient<IRequestContextFactory, CustomRequestContextFactory>();
```

---