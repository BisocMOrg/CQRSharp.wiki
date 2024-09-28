## Attributes

### Overview of Attributes

Attributes allow you to inject cross-cutting concerns into your command and query handling process without modifying the handlers themselves.

### Pre-Command Attributes

Implement the `IPreCommandAttribute` interface to define logic that runs before a command or query is handled.

```csharp
using CQRSharp.Core.Pipeline;
using System;
using System.Threading;
using System.Threading.Tasks;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class ValidateAttribute : Attribute, IPreCommandAttribute
{
    public Task OnBeforeHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Validation logic
        return Task.CompletedTask;
    }
}
```

### Post-Command Attributes

Implement the `IPostCommandAttribute` interface to define logic that runs after a command or query is handled.

```csharp
using CQRSharp.Core.Pipeline;
using System;
using System.Threading;
using System.Threading.Tasks;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class AuditAttribute : Attribute, IPostCommandAttribute
{
    public Task OnAfterHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Auditing logic
        return Task.CompletedTask;
    }
}
```

### Using Attributes

Apply attributes to your command or query classes.

```csharp
[Validate]
[Audit]
public class DeleteUserCommand : ICommand
{
    public Guid UserId { get; set; }
}
```

---

## Pipeline Behaviors

### Overview of Pipeline Behaviors

Pipeline behaviors are middleware components that wrap the execution of commands and queries, allowing you to apply logic globally.

### Creating a Pipeline Behavior

Implement the `IPipelineBehavior<TRequest, TResult>` interface to create a pipeline behavior.

```csharp
using CQRSharp.Core.Pipeline;
using System;
using System.Threading;
using System.Threading.Tasks;

public class LoggingBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
{
    public async Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<Task<TResult>> next)
    {
        Console.WriteLine($"Handling {typeof(TRequest).Name}");
        var result = await next();
        Console.WriteLine($"Handled {typeof(TRequest).Name}");
        return result;
    }
}
```

### Registering Pipeline Behaviors

Register pipeline behaviors in your dependency injection container with the extension method provided by the library - `AddPipelines`.

```csharp
services.AddPipelines(typeof(LoggingBehavior<,>));
```

### Built-In Pipeline Behaviors

The library features built-in pipeline behaviors that may assist better in the future. Currently, they are quite scarce, but there are plans for more in the future.

Currently planned behaviors are:
- Validation
- Resilience/Retry
- Authorization
- Transaction - allows for command execution to be within a database transaction.
- Performance Monitoring - integration with Sentry and other monitoring frameworks.

| **Behavior**               | **Description**                                                                                                                                                                                                                   | **Registration**                                                                                                                                  |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **ExecutionLoggingBehavior** | Performs entry & exit logging. Logs command/query context, if applicable. Useful for debugging and monitoring.                                                                                                                  | `services.AddPipelines(typeof(ExecutionLoggingBehavior<,>));`                                                                                    |
| **TimeoutBehavior**         | Enforces a timeout for commands/queries. If execution exceeds the specified timeout duration, the command/query is canceled, and a `TimeoutException` is thrown.                                                                 | `services.AddPipelines(typeof(TimeoutBehavior<,>));`                                                                                            |