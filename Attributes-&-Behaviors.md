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