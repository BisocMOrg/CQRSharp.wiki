## Attributes

### Overview of Attributes

Attributes allow you to inject cross-cutting concerns into your command and query handling process without modifying the handlers themselves. Each attribute contains a `Priority` `int` that requires implementation via the interface, and dictates the priority in which this attribute should be executed. The lower the priority, the earlier it will execute.

### Pre-Command Attributes

Implement the `IPreCommandAttribute` interface to define logic that runs before a command or query is handled.

```csharp
using CQRSharp.Core.Pipeline;
using System;
using System.Threading;
using System.Threading.Tasks;

[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class ValidateAttribute(int priority) : Attribute, IPreCommandAttribute
{
    public int Priority => priority;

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
public class AuditAttribute(int priority) : Attribute, IPostCommandAttribute
{
    public int Priority => priority;

    public Task OnAfterHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Auditing logic
        return Task.CompletedTask;
    }
}
```

### Command Interceptors

Command interceptors combine the usage of both pre- and post- execution attributes:

```csharp
    [AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
    public sealed class LogAttribute : Attribute, ICommandInterceptor
    {
        public int Priority => 1;

        public Task OnAfterHandle(IExecutable request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
        {
            // Post-execution logic
        }

        public Task OnBeforeHandle(IExecutable request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
        {
           // Pre-execution logic
        }
    }
```

### Using Attributes

Apply attributes to your command or query classes.

```csharp
[Validate(1)]
[Audit(1)]
public class DeleteUserCommand : CommandBase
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

Pipeline behaviors are now automatically registered. All pipeline behaviors are registered as `Transient`. Ensure that the desired pipeline behaviors are in the assemblies that you are passing to the `.AddCqrs` DI extension.

### Exempting Commands from Behaviors

The library features a marker attribute - `PipelineExemptionAttribute` - which allows certain commands to be exempt from the effects of global pipeline behaviors, if needed. 

```csharp
    [PipelineExemption(typeof(TimeoutBehavior<,>))]
    public class CreateUserCommand : CommandBase
    {
        public required string Username { get; set; }

        [SensitiveData]
        public required string Email { get; set; }
    }
```

The snippet above demonstrates how to implement the exemptions.

### Built-In Pipeline Behaviors

The library features built-in pipeline behaviors that may assist better in the future. Currently, they are quite scarce, but there are plans for more in the future.

Currently planned behaviors are:
- Validation
- Authorization
- Transaction - allows for command execution to be within a database transaction.
- Performance Monitoring - integration with Sentry and other monitoring frameworks.

| **Behavior**               | **Description**                                                                                                                                                                                                                   |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ExecutionLoggingBehavior** | Performs entry & exit logging. Logs command/query context, if applicable. Useful for debugging and monitoring. Use `SensitiveData` marker attribute on your properties that you would like censored.                                                                                                                  |
| **TimeoutBehavior**         | Enforces a timeout for commands/queries. If execution exceeds the specified timeout duration, the command/query is canceled, and a `TimeoutException` is thrown.                                                                 |
| **ResilienceBehavior**           | Automatically retries a command/query if an exception occurs. Useful for handling transient errors, such as network failures or database timeouts. |

### **Important Note**
When configuring the order of pipeline behaviors, be mindful of how behaviors interact with one another:
- **RetryBehavior** should wrap behaviors like `TimeoutBehavior` to ensure that any timeout or transient errors are caught and retried appropriately.
