## Overview of Attributes

Attributes in **CQRSharp** let you inject cross-cutting concerns into your command and query handling process without modifying the handlers themselves. You can attach multiple attributes to the same command or query class, each addressing a different aspect of the pipeline (e.g. validation, logging, auditing, etc.).  

Each attribute has a `Priority` (or analogous property) that indicates in what order it should be executed. A lower numeric value means higher priority and therefore earlier execution in that particular phase (pre-handle or post-handle).

In addition to **Pre-Command** and **Post-Command** attribute categories, CQRSharp also provides **Command Interceptors**, which unify both phases. Finally, CQRSharp provides specialized attributes for deeper customization, such as skipping pipeline behaviors or marking properties as sensitive.

---

## Pre-Command Attributes

Any attribute that implements the `IPreHandlerAttribute` will be detected by CQRSharp and invoked **before** the command or query is handled. A typical usage scenario is to perform validations, transformations, or checks prior to executing the primary logic in your handler.

Example:

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class ValidateAttribute(int priority) : Attribute, IPreHandlerAttribute
{
    public int Priority => priority;

    public Task OnBeforeHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Perform validation logic here
        return Task.CompletedTask;
    }
}
```

**Usage**:

```csharp
[Validate(1)]
public class CreateUserCommand : CommandBase
{
    // ...
}
```

When the dispatcher encounters a `CreateUserCommand`, it will look for all attributes that implement `IPreHandlerAttribute`, sort them by their `Priority`, and invoke their `OnBeforeHandle` method in ascending priority order (lowest value first).

---

## Post-Command Attributes

Any attribute that implements the `IPostHandlerAttribute` will be detected by CQRSharp and invoked **after** the command or query has been handled. Typical usage scenarios include auditing, logging, or post-processing tasks that only make sense after the request successfully completes.

Example:

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public class AuditAttribute(int priority) : Attribute, IPostHandlerAttribute
{
    public int Priority => priority;

    public Task OnAfterHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Auditing logic here
        return Task.CompletedTask;
    }
}
```

**Usage**:

```csharp
[Audit(2)]
public class DeleteUserCommand : CommandBase
{
    public Guid UserId { get; set; }
}
```

Just like pre-command attributes, **post-command** attributes are also sorted by their `Priority`. They will be executed in ascending order after the dispatcher finishes running the main handler logic.

---

## Command Interceptors

Sometimes you may want to perform both **pre-** and **post-** handling logic in a single attribute. For that, implement the `ICommandInterceptor`, which extends both `IPreHandlerAttribute` and `IPostHandlerAttribute`.

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = true)]
public sealed class LogAttribute : Attribute, ICommandInterceptor
{
    public int Priority => 1;

    public Task OnBeforeHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Pre-execution logic
        return Task.CompletedTask;
    }

    public Task OnAfterHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)
    {
        // Post-execution logic
        return Task.CompletedTask;
    }
}
```

**Usage**:

```csharp
[Log]
public class ApproveOrderCommand : CommandBase
{
    // ...
}
```

The dispatcher will invoke `OnBeforeHandle` during the pre-handle phase and `OnAfterHandle` during the post-handle phase, both within one attribute.

---

## Additional Attribute Types

CQRSharp includes several attribute classes to handle more specialized scenarios. Although they are not *strictly* pre- or post-handler attributes, they do enable advanced usage patterns by guiding the behavior of the dispatcher and pipeline.

### **`PipelineExemptionAttribute`**

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class PipelineExemptionAttribute(Type exemptedPipeline) : Attribute
{
    public Type ExemptedPipeline { get; }
    // ...
}
```

**Purpose**: Excludes a request from a specific pipeline behavior. For example, if you have a pipeline behavior that enforces rate-limiting, and you want to skip it for a particular command, you can apply `[PipelineExemption(typeof(RateLimitingBehavior<,>))]` to that command class.

**Example**:

```csharp
[PipelineExemption(typeof(ResilienceBehavior<,>))]
public class SpecialCommand : CommandBase
{
    // This command will skip the ResilienceBehavior pipeline
}
```

### **`PipelinePriorityAttribute`**

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class PipelinePriorityAttribute(int priority) : Attribute
{
    public const int DefaultPriority = int.MaxValue / 2;
    public int Priority { get; }
}
```

**Purpose**: Controls the order in which pipeline behaviors (e.g., `IPipelineBehavior<TRequest, TResult>`) are registered and executed. Lower values represent higher priority in pipeline execution.

You apply it **to a pipeline behavior class** (e.g., a type implementing `IPipelineBehavior<TRequest, TResult>`). For example:

```csharp
[PipelinePriority(int.MinValue)] 
public sealed class RateLimitingBehavior<TRequest, TResult>
    : IPipelineBehavior<TRequest, TResult> where TRequest : RequestBase
{
    // ...
}
```

This ensures that the `RateLimitingBehavior` runs first (because `int.MinValue` is the lowest possible integer).

### **`SensitiveDataAttribute`**

```csharp
[AttributeUsage(AttributeTargets.Property)]
public sealed class SensitiveDataAttribute : Attribute;
```

**Purpose**: Marks properties containing sensitive data so that they can be redacted by the library’s internal logging or other instrumentation (e.g., `CommandSanitizer`).

**Example**:

```csharp
public class UpdateUserProfileCommand : CommandBase
{
    [SensitiveData]
    public string? Password { get; set; }

    public string? DisplayName { get; set; }
}
```

If `EnableSensitiveDataLogging` is set to `false` in the `DispatcherOptions`, the dispatcher will redact (replace with `***REDACTED***`) any property marked `[SensitiveData]`.

---

## Using Attributes

Add attributes directly to your command or query class. For example, you can combine multiple attributes:

```csharp
[Validate(1)]
[Audit(2)]
[Log] // This is a command interceptor, covers both pre- and post-phases
public class DeleteUserCommand : CommandBase
{
    public Guid UserId { get; set; }
}
```

When the dispatcher processes `DeleteUserCommand`, it will:

1. Find all **pre-handle** attributes (including interceptor logic that belongs to `OnBeforeHandle`).
2. Sort them by ascending priority (lowest numeric value first).
3. Execute them in that order.
4. **Invoke** the main handler (`Handle` method).
5. Find all **post-handle** attributes (including interceptor logic for `OnAfterHandle`).
6. Again, sort them by ascending priority.
7. Execute them in that order.

If you use `[PipelineExemption]` on `DeleteUserCommand`, the dispatcher will skip any pipeline behaviors matching the `ExemptedPipeline` that you specify. If the command has properties annotated with `[SensitiveData]`, they will be automatically redacted if `EnableSensitiveDataLogging` is turned off.

---

## Referenced Interfaces

### `IPreHandlerAttribute` Interface

Attributes implementing this interface are run *before* the request’s handler executes.  
**Key property**: `int PreHandlerExecutionPriority` (alias `Priority` in many examples).  
**Key method**: `Task OnBeforeHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)`.

### `IPostHandlerAttribute` Interface

Attributes implementing this interface are run *after* the request’s handler completes.  
**Key property**: `int PostHandlerExecutionPriority` (also sometimes `Priority`).  
**Key method**: `Task OnAfterHandle(IRequest request, IServiceProvider serviceProvider, CancellationToken cancellationToken)`.

### `ICommandInterceptor` Interface

Represents an attribute that runs both *before* and *after* the request handler. Combines `IPreHandlerAttribute` and `IPostHandlerAttribute`.

---
