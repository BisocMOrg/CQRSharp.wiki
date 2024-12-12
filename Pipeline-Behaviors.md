### Overview
Pipeline behaviors allow you to define reusable middleware for commands and queries, such as logging, validation, and retry policies.

### Built-in Behaviors
1. **Execution Logging:** Logs details of command and query execution.
2. **Resilience:** Handles retries for transient failures.
3. **Timeout:** Cancels execution if it exceeds a predefined timeout.

### Custom Behavior Example
#### Custom Behavior
```csharp
public class ValidationBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
    where TRequest : RequestBase
{
    public async Task<TResult> Handle(TRequest request, CancellationToken cancellationToken, Func<CancellationToken, Task<TResult>> next)
    {
        // Perform validation
        if (request == null) throw new ArgumentNullException(nameof(request));

        return await next(cancellationToken);
    }
}
```

#### Registration
```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
```

---