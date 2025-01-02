## Introduction to Pipeline Behaviors

A **pipeline behavior** is a middleware component that wraps the execution of commands and queries in a CQRS system. When you dispatch a request (either a command or a query), it passes through a chain of pipeline behaviors before (and after) reaching the final request handler. Each pipeline behavior can:

1. Pre-process the request (e.g., logging, validation, rate-limiting).
2. Pass execution to the next component in the pipeline.
3. Post-process the result once the next component completes.

By structuring functionality in this way, you centralize cross-cutting concerns—such as logging, retries, or security checks—without scattering them throughout individual handlers.

---

## Creating a Pipeline Behavior

To create a new pipeline behavior, implement the `IPipelineBehavior<TRequest, TResult>` interface. This interface defines a single method, `Handle`, which receives three parameters:

1. **`TRequest request`** – The command or query being handled.
2. **`CancellationToken cancellationToken`** – A token for signaling cancellation.
3. **`Func<CancellationToken, Task<TResult>> next`** – A delegate representing the next step in the pipeline. Invoking `next(cancellationToken)` passes control forward to either the next pipeline behavior or the actual handler.

Below is a simple example for a logging pipeline behavior:

```csharp
public class LoggingBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
    where TRequest : RequestBase
{
    public async Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<CancellationToken, Task<TResult>> next)
    {
        // Pre-processing: log the request.
        Console.WriteLine($"Handling {typeof(TRequest).Name}");
        
        // Invoke the next behavior or the handler in the pipeline.
        var result = await next(cancellationToken);

        // Post-processing: log completion.
        Console.WriteLine($"Handled {typeof(TRequest).Name}");

        return result;
    }
}
```
---

## Registration and Discovery

The library automatically scans assemblies passed into the `AddCqrs` method for any classes implementing `IPipelineBehavior<TRequest, TResult>`. All discovered pipeline behaviors are registered as **transient** services. This means that for each request, the DI container will instantiate a fresh instance of every pipeline behavior in the chain.

When you call:

```csharp
services.AddCqrs(configureOptions: options => 
{
    // e.g., options.RunMode = RunMode.Async;
}, assemblies: new[] { Assembly.GetExecutingAssembly() });
```

...the library will:
1. Add the built-in pipeline behaviors (such as `ExecutionLoggingBehavior`, `ResilienceBehavior`, `TimeoutBehavior`, etc.).
2. Scan the provided assemblies and automatically add your custom pipeline behaviors.
3. Sort the behaviors by **priority** if a `[PipelinePriority]` attribute is present (see below).

> **Tip**: If your pipeline behaviors or request handlers are defined in multiple assemblies, pass all relevant assemblies to `.AddCqrs` to ensure automatic discovery.

---

## Pipeline Priority

By default, all pipeline behaviors are ordered in increasing order of their **priority** values. To customize the order of execution:

1. Add `[PipelinePriority(int priority)]` to your class:
   ```csharp
   [PipelinePriority(10)]
   public sealed class RateLimitingBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
   {
       // ...
   }
   ```

2. **Lower numbers** represent **higher priority**. A behavior with a priority of `1` will run before a behavior with a priority of `2`.
3. If the attribute is omitted, the library uses `int.MaxValue / 2` as the default priority, effectively pushing that behavior to the end of the pipeline.

For example, you might want a **rate-limiting** check (priority = 0 or `int.MinValue`) to happen before anything else, then a **timeout** check (priority = 100) to wrap the request, and finally a **logging** step (priority = `int.MaxValue`) at the very end.

---

## Built-In Behaviors

The library comes with several built-in pipeline behaviors:

1. **ExecutionLoggingBehavior**:
   - Logs the start and completion of each request.
   - Conditionally logs request context information (depending on `DispatcherOptions.EnableExecutionContextLogging` and `DispatcherOptions.EnableSensitiveDataLogging`).
   - Runs by default at the end of the pipeline (highest priority value).

2. **ResilienceBehavior**:
   - Adds retry logic for transient failures up to `DispatcherOptions.MaxRetries`.
   - Catches and rethrows a variety of exceptions while optionally logging them.

3. **TimeoutBehavior**:
   - Enforces a time limit (`DispatcherOptions.Timeout`) for the overall request’s execution.
   - If time expires, throws a `TimeoutException`.

4. **RateLimitingBehavior**:
   - Checks token buckets (per user or globally) to see if a request should be allowed or blocked, according to `RateLimiterOptions`.
   - Throws a `RateLimitExceededException` when out of tokens.

> **Note**: All these behaviors are discovered and registered automatically. You can exempt your request from one or more behaviors if needed (see below).

---

## Exempting Requests from Pipeline Behaviors

Certain pipeline behaviors may not be relevant for every request. For example, you may want to **skip** the `TimeoutBehavior` for a specific command. You can accomplish this with the `[PipelineExemptionAttribute]`:

```csharp
[PipelineExemption(typeof(TimeoutBehavior<,>))]
public class CreateUserCommand : CommandBase
{
    public required string Username { get; set; }
    
    [SensitiveData]
    public required string Email { get; set; }
}
```

When the `Dispatcher` sees this attribute on the request type, it **skips** that pipeline behavior for **only** this command. This approach gives you granular control over cross-cutting concerns.

---

## Further Scenarios

### 1. Multiple Exemptions

A single request class can include multiple `[PipelineExemption]` attributes if you want to exclude it from multiple behaviors. For example, a command might look like this:

```csharp
[PipelineExemption(typeof(TimeoutBehavior<,>))]
[PipelineExemption(typeof(RateLimitingBehavior<,>))]
public class SpecialCaseCommand : CommandBase
{
    // ...
}
```

### 2. Combining Built-In and Custom Behaviors

You can combine custom behaviors with the library’s built-in ones. For instance, you can add a `ValidationBehavior` of your own:

```csharp
[PipelinePriority(5)]
public class ValidationBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
    where TRequest : RequestBase
{
    public async Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<CancellationToken, Task<TResult>> next)
    {
        // Perform some validation logic here
        if (!IsValid(request))
            throw new ValidationException("The request is invalid.");
        
        // If valid, proceed
        return await next(cancellationToken);
    }

    private bool IsValid(TRequest request)
    {
        // Your custom validation logic
        return true;
    }
}
```

The **priority** of this behavior is `5`, which means it will run **after** any behaviors with a lower priority but **before** those with a higher priority.

### 3. Logging of Sensitive Data

If `DispatcherOptions.EnableSensitiveDataLogging` is `false`, properties on your request classes marked with `[SensitiveData]` are redacted in the logs. If you set `EnableSensitiveDataLogging = true`, the `ExecutionLoggingBehavior` will display all property values.

---