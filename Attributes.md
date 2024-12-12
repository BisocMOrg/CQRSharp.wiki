### Overview of Attributes

Attributes allow you to inject cross-cutting concerns into your command and query handling process without modifying the handlers themselves. Each attribute contains a `Priority` `int` that dictates the priority in which this attribute should be executed. The lower the priority, the earlier it will execute.

### Pre-Command Attributes

Implement the `IPreHandlerAttribute` interface to define logic that runs before a command or query is handled.

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class ValidateAttribute(int priority) : Attribute, IPreHandlerAttribute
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

Implement the `IPostHandlerAttribute` interface to define logic that runs after a command or query is handled.

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class AuditAttribute(int priority) : Attribute, IPostHandlerAttribute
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

Command interceptors combine the usage of both pre- and post-execution attributes:

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public sealed class LogAttribute : Attribute, ICommandInterceptor
{
    public int Priority => 1;

    public Task OnAfterHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Post-execution logic
    }

    public Task OnBeforeHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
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