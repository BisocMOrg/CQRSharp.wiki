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
services.AddCqrs(options =>
{
    options.EnableExecutionContextLogging = true;
    options.RunMode = RunMode.Async;
}, Assembly.GetExecutingAssembly());
```

---