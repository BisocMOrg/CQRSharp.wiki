## Getting Started

To begin using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
```
dotnet add package CQRSharp
```

or, via PM:

```
NuGet\Install-Package CQRSharp
```

2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

## Initialization

Below is an example initialization of the CQRS system. For more options, advise the IntelliSense suggestions, as the library features rich XML documentation.

```csharp
                //Add CQRSharp to the services, scanning the current assembly for handlers and attributes
                services.AddCqrs(options =>
                {
                    // Enable execution context logging
                    options.EnableExecutionContextLogging = true;

                    // Disable sensitive data logging to show the redaction
                    options.EnableSensitiveDataLogging = false;

                    // Synchronous run mode so we can observe results directly
                    options.RunMode = RunMode.Sync;

                    options.Timeout = TimeSpan.FromSeconds(10);
                    options.MaxRetries = 3;

                }, Assembly.GetExecutingAssembly())
                .AddRateLimiting(options =>
                {
                    //RateLimiting is a required implementation, and MUST be configured.
                    options.MaxTokens = 5;
                    options.ReplenishRatePerSecond = 1;
                    options.Scope = RateLimitScope.Global;
                });
                
                //Register custom context factory. Make sure this happens AFTER AddCqrs, so we override the default context factory.
                services.AddTransient<IRequestContextFactory, CustomRequestContextFactory>();
```

---