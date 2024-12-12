### Overview of Pipeline Behaviors

Pipeline behaviors are middleware components that wrap the execution of commands and queries, allowing you to apply logic globally.

### Creating a Pipeline Behavior

Implement the `IPipelineBehavior<TRequest, TResult>` interface to create a pipeline behavior.

```csharp
public class LoggingBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
{
    public async Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<CancellationToken, Task<TResult>> next)
    {
        Console.WriteLine($"Handling {typeof(TRequest).Name}");
        var result = await next();
        Console.WriteLine($"Handled {typeof(TRequest).Name}");
        return result;
    }
}
```

### Registering Pipeline Behaviors

Pipeline behaviors are now automatically registered. All pipeline behaviors are registered as `Transient`. Ensure that the desired pipeline behaviors are in the assemblies passed to `.AddCqrs`.

### Exempting Commands from Behaviors

The library features a marker attribute—`PipelineExemptionAttribute`—which allows certain commands to be exempt from the effects of global pipeline behaviors.

```csharp
[PipelineExemption(typeof(TimeoutBehavior<,>))]
public class CreateUserCommand : CommandBase
{
    public required string Username { get; set; }

    [SensitiveData]
    public required string Email { get; set; }
}
```

---
