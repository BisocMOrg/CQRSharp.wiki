## Examples

### Defining a Command

```csharp
using CQRSharp.Interfaces.Markers;

[Validate]
public class UpdateUserCommand : CommandBase
{
    public Guid UserId { get; set; }
    public string Email { get; set; }
}
```

### Implementing a Command Handler

```csharp
using CQRSharp.Interfaces.Handlers;
using CQRSharp.Data;
using System.Threading;
using System.Threading.Tasks;

public class UpdateUserCommandHandler : ICommandHandler<UpdateUserCommand>
{
    public Task<Unit> Handle(UpdateUserCommand command, CancellationToken cancellationToken)
    {
        // Update user logic
        return Task.FromResult(Unit.Value);
    }
}
```

### Defining a Query

```csharp
using CQRSharp.Interfaces.Markers;

public class GetAllUsersQuery : QueryBase<List<UserDto>>
{
    // Any query parameters
}
```

### Implementing a Query Handler

```csharp
using CQRSharp.Interfaces.Handlers;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public class GetAllUsersQueryHandler : IQueryHandler<GetAllUsersQuery, List<UserDto>>
{
    public Task<List<UserDto>> Handle(GetAllUsersQuery query, CancellationToken cancellationToken)
    {
        // Retrieve users
        return Task.FromResult(new List<UserDto> { /* ... */ });
    }
}
```

### Creating a Pipeline Behavior Example

```csharp
using CQRSharp.Core.Pipeline;
using System;
using System.Threading;
using System.Threading.Tasks;

public class ValidationBehavior<TRequest, TResult> : IPipelineBehavior<TRequest, TResult>
{
    public async Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<Task<TResult>> next)
    {
        // Validation logic before the next delegate
        // ...

        var result = await next();

        // Logic after the next delegate
        // ...

        return result;
    }
}
```

### Using Attributes Example

Apply custom attributes to your commands or queries.

```csharp
[Validate]
[Audit]
public class RegisterUserCommand : CommandBase
{
    public string Username { get; set; }
    public string Password { get; set; }
}
```

---

## Best Practices

- **Separate Commands and Queries**: Follow the CQRS pattern by keeping commands (write operations) and queries (read operations) separate.
- **Keep Handlers Focused**: Handlers should contain minimal logic and delegate to other services or repositories as necessary.
- **Use Pipeline Behaviors for Cross-Cutting Concerns**: Implement concerns like logging, validation, and exception handling as pipeline behaviors.
- **Avoid Business Logic in Attributes**: Attributes should be used for simple, reusable cross-cutting concerns, not complex business logic.
- **Manage Service Lifetimes Carefully**: Be mindful of how services are registered and injected to prevent issues related to service lifetimes.

---

## FAQs

### How do I register multiple assemblies with handlers and behaviors?

Pass all relevant assemblies to the `AddCQRS` method.

```csharp
services.AddCQRS(Assembly.GetExecutingAssembly(), typeof(SomeOtherType).Assembly);
```

### Can I use dependency injection in my attributes?

Attributes in .NET are instantiated via reflection and do not support constructor injection. However, you can use the `IServiceProvider` parameter in the `OnBeforeHandle` and `OnAfterHandle` methods to resolve services.

```csharp
public Task OnBeforeHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
{
    var myService = serviceProvider.GetService<IMyService>();
    // Use myService
    return Task.CompletedTask;
}
```

### How do I control the order of pipeline behaviors?

Pipeline behaviors are executed in the order they are registered in the dependency injection container. Register them in the desired order of execution.

```csharp
services.AddPipelines(typeof(FirstBehavior<,>), typeof(SecondBehavior<,>));
// FirstBehavior will be executed before SecondBehavior
```

### Are attributes and pipeline behaviors mutually exclusive?

No, attributes and pipeline behaviors serve different purposes and can be used together. Attributes are applied to specific commands or queries, while pipeline behaviors are applied globally to all commands and queries.

### My query/command/notification/handler classes do not get registered by the DI container.

Please make sure that all your classes that you want to be auto-registered by the extension method are exposed to the assembly - you must use the `public` keyword, otherwise it could slip out and not be seen.

---