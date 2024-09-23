# CQRSharp Wiki Documentation

Welcome to the **CQRSharp** wiki! This documentation is designed to help you understand and effectively use the CQRSharp CQRS framework in your .NET applications.

---

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Commands and Command Handlers](#commands-and-command-handlers)
- [Queries and Query Handlers](#queries-and-query-handlers)
- [Dispatcher](#dispatcher)
- [Attributes](#attributes)
  - [Pre-Command Attributes](#pre-command-attributes)
  - [Post-Command Attributes](#post-command-attributes)
- [Pipeline Behaviors](#pipeline-behaviors)
- [Dependency Injection Registration](#dependency-injection-registration)
  - [Service Lifetimes and Scopes](#service-lifetimes-and-scopes)
  - [Important Warnings](#important-warnings)
- [Examples](#examples)
  - [Defining a Command](#defining-a-command)
  - [Implementing a Command Handler](#implementing-a-command-handler)
  - [Defining a Query](#defining-a-query)
  - [Implementing a Query Handler](#implementing-a-query-handler)
  - [Creating Pipeline Behaviors](#creating-pipeline-behaviors)
  - [Using Attributes](#using-attributes)
- [Best Practices](#best-practices)
- [FAQs](#faqs)
- [Contributing](#contributing)

---

## Introduction

**CQRSharp** is a lightweight, attribute-driven CQRS (Command Query Responsibility Segregation) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns through attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To start using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

## Commands and Command Handlers

### Commands

Commands represent intentions to perform actions that modify the state of the system. They implement the `ICommand` interface.

```csharp
using CQRSharp.Interfaces.Markers;

public class CreateUserCommand : ICommand
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```

### Command Handlers

Command handlers process commands. They implement the `ICommandHandler<TCommand>` interface.

```csharp
using CQRSharp.Interfaces.Handlers;
using CQRSharp.Data;
using System.Threading;
using System.Threading.Tasks;

public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public Task<Unit> Handle(CreateUserCommand command, CancellationToken cancellationToken)
    {
        // Command handling logic
        return Task.FromResult(Unit.Value);
    }
}
```

---

## Queries and Query Handlers

### Queries

Queries retrieve data without modifying the system's state. They implement the `IQuery<TResult>` interface.

```csharp
using CQRSharp.Interfaces.Markers;

public class GetUserByIdQuery : IQuery<UserDto>
{
    public Guid UserId { get; set; }
}
```

### Query Handlers

Query handlers process queries. They implement the `IQueryHandler<TQuery, TResult>` interface.

```csharp
using CQRSharp.Interfaces.Handlers;
using System.Threading;
using System.Threading.Tasks;

public class GetUserByIdQueryHandler : IQueryHandler<GetUserByIdQuery, UserDto>
{
    public Task<UserDto> Handle(GetUserByIdQuery query, CancellationToken cancellationToken)
    {
        // Query handling logic
        return Task.FromResult(new UserDto { /* ... */ });
    }
}
```

---

## Dispatcher

The dispatcher is responsible for sending commands and queries to their respective handlers and managing their execution.

### Sending Commands

```csharp
var createUserCommand = new CreateUserCommand
{
    Username = "john_doe",
    Email = "john@example.com"
};

await dispatcher.Send(createUserCommand);
```

### Executing Queries

```csharp
var getUserQuery = new GetUserByIdQuery
{
    UserId = Guid.NewGuid()
};

UserDto user = await dispatcher.Query(getUserQuery);
```

---

## Attributes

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

---

## Pipeline Behaviors

Pipeline behaviors are middleware components that can globally apply cross-cutting concerns to all commands and queries.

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

Register pipeline behaviors in your dependency injection container.

```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
```

---

## Dependency Injection Registration

### Service Registration

Use the provided extension method to register the dispatcher, handlers, and pipeline behaviors.

```csharp
services.AddDispatcher(Assembly.GetExecutingAssembly());
```

### Service Lifetimes and Scopes

It's crucial to understand service lifetimes when registering dependencies to avoid issues like unintended singleton behavior or injecting transient services into singletons.

- **Singleton**: A single instance is created and shared throughout the application's lifetime.
- **Scoped**: A new instance is created per scope. In web applications, this typically corresponds to a request.
- **Transient**: A new instance is created each time it is requested.

### Important Warnings

- **Avoid Capturing Scoped Services in Singletons**: Do not inject scoped or transient services into singletons. This can cause unintended behavior and memory leaks.
- **Do Not Resolve Scoped Services from the Root `IServiceProvider`**: Always create a scope when resolving scoped services to ensure proper disposal.

**Example Warning**:

```csharp
// This is incorrect and can cause issues
var service = serviceProvider.GetService<IScopedService>();

// Correct approach
using (var scope = serviceProvider.CreateScope())
{
    var scopedService = scope.ServiceProvider.GetService<IScopedService>();
    // Use scopedService
}
```

---

## Examples

### Defining a Command

```csharp
using CQRSharp.Interfaces.Markers;

[Validate]
public class UpdateUserCommand : ICommand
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

public class GetAllUsersQuery : IQuery<List<UserDto>>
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

### Creating Pipeline Behaviors

Refer to the [Pipeline Behaviors](#pipeline-behaviors) section for details.

### Using Attributes

Refer to the [Attributes](#attributes) section for details.

---

## Best Practices

- **Separate Commands and Queries**: Follow the CQRS pattern by separating commands (write operations) from queries (read operations).
- **Keep Handlers Focused**: Handlers should contain minimal logic, delegating to services or repositories as needed.
- **Use Pipeline Behaviors for Cross-Cutting Concerns**: Implement logging, validation, and exception handling as pipeline behaviors.
- **Avoid Business Logic in Attributes**: Attributes should be used for simple cross-cutting concerns, not complex business logic.
- **Manage Service Lifetimes Carefully**: Be mindful of service lifetimes to avoid memory leaks and unintended behavior.

---

## FAQs

### **Q: How do I register multiple assemblies with handlers and behaviors?**

**A:** Pass all relevant assemblies to the `AddDispatcher` method.

```csharp
services.AddDispatcher(Assembly.GetExecutingAssembly(), typeof(SomeOtherType).Assembly);
```

### **Q: Can I use dependency injection in my attributes?**

**A:** Attributes in .NET are instantiated via reflection and do not support constructor injection. However, you can use the `IServiceProvider` parameter in the `OnBeforeHandle` and `OnAfterHandle` methods to resolve services.

```csharp
public Task OnBeforeHandle(object command, IServiceProvider serviceProvider, CancellationToken cancellationToken)
{
    var myService = serviceProvider.GetService<IMyService>();
    // Use myService
    return Task.CompletedTask;
}
```

### **Q: How do I control the order of pipeline behaviors?**

**A:** Pipeline behaviors are executed in the order they are registered in the dependency injection container. Register them in the desired order of execution.

---

## Contributing

Contributions are welcome! Please refer to the [Contributing Guidelines](#) for more information.

---

**Thank you for using CQRSharp!** If you have any questions or need further assistance, feel free to open an issue or reach out to the maintainers.

# License

This project is licensed under the [MIT License](LICENSE).

---

# Additional Pages

## Attributes

### Overview

Attributes in CQRSharp allow you to inject cross-cutting concerns directly into your commands and queries without modifying the handlers.

### Implementing Attributes

- **Pre-Command Attributes**: Implement `IPreCommandAttribute`.
- **Post-Command Attributes**: Implement `IPostCommandAttribute`.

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

### Resolving Services in Attributes

Use the `IServiceProvider` parameter to resolve dependencies.

---

## Pipeline Behaviors

### Overview

Pipeline behaviors are middleware components that wrap the execution of commands and queries, allowing you to apply logic globally.

### Creating a Pipeline Behavior

Implement the `IPipelineBehavior<TRequest, TResult>` interface.

```csharp
public interface IPipelineBehavior<TRequest, TResult>
{
    Task<TResult> Handle(
        TRequest request,
        CancellationToken cancellationToken,
        Func<Task<TResult>> next);
}
```

### Common Pipeline Behaviors

- **LoggingBehavior**: Logs the handling of commands and queries.
- **ValidationBehavior**: Validates commands and queries before they reach the handler.
- **ExceptionHandlingBehavior**: Catches and handles exceptions thrown during execution.

### Registering Pipeline Behaviors

Register pipeline behaviors as open generic types.

```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
```

**Order Matters**: Behaviors are executed in the order they are registered.

---

## Dependency Injection Registration

### Service Lifetimes and Scopes

Understanding service lifetimes is crucial for the correct functioning of your application.

- **Singleton**: Shared across the application lifetime.
- **Scoped**: Shared within a scope (e.g., a web request).
- **Transient**: A new instance is created each time.

### Registering Services

- **Handlers**: Typically registered as transient.
- **Pipeline Behaviors**: Can be transient or singleton, depending on their dependencies.

### Important Warnings

- **Do Not Inject Transient Services into Singletons**: This can lead to capturing stale or unintended instances.
- **Avoid Using the Root `IServiceProvider` to Resolve Scoped Services**: Always create a scope when resolving scoped services to ensure proper disposal and lifetime management.

### Example of Incorrect Usage

```csharp
public class SingletonService
{
    private readonly IScopedService _scopedService;

    public SingletonService(IScopedService scopedService)
    {
        _scopedService = scopedService; // This is incorrect
    }
}
```

### Correct Usage

```csharp
public class ScopedServiceConsumer
{
    private readonly IScopedService _scopedService;

    public ScopedServiceConsumer(IScopedService scopedService)
    {
        _scopedService = scopedService;
    }
}
```

---

## Best Practices for Service Lifetimes

- **Match Lifetimes Appropriately**: Services should depend on other services of the same or shorter lifetime.
- **Use Scoped Services for Database Contexts**: Ensures a single context per request.
- **Be Cautious with Singletons**: They live for the application's lifetime and can hold onto resources longer than intended.

---

**Note**: Always review the lifetimes of your services and their dependencies to prevent issues like memory leaks or unintended behavior.
