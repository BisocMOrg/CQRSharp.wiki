# CQRSharp Wiki Documentation

Welcome to the **CQRSharp** documentation. This guide provides comprehensive information on using the CQRSharp CQRS framework in .NET applications.

---

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Commands and Command Handlers](#commands-and-command-handlers)
  - [Commands](#commands)
  - [Command Handlers](#command-handlers)
- [Queries and Query Handlers](#queries-and-query-handlers)
  - [Queries](#queries)
  - [Query Handlers](#query-handlers)
- [Dispatcher](#dispatcher)
  - [Sending Commands](#sending-commands)
  - [Executing Queries](#executing-queries)
- [Attributes](#attributes)
  - [Overview](#overview-of-attributes)
  - [Pre-Command Attributes](#pre-command-attributes)
  - [Post-Command Attributes](#post-command-attributes)
  - [Using Attributes](#using-attributes)
- [Pipeline Behaviors](#pipeline-behaviors)
  - [Overview](#overview-of-pipeline-behaviors)
  - [Creating a Pipeline Behavior](#creating-a-pipeline-behavior)
  - [Registering Pipeline Behaviors](#registering-pipeline-behaviors)
- [Dependency Injection Registration](#dependency-injection-registration)
  - [Service Registration](#service-registration)
  - [Service Lifetimes and Scopes](#service-lifetimes-and-scopes)
    - [Handlers](#handlers)
    - [Dispatcher](#dispatcher-lifetime)
    - [Pipeline Behaviors](#pipeline-behaviors-lifetime)
    - [Attributes](#attributes-lifetime)
    - [Important Warnings](#important-warnings)
- [Examples](#examples)
  - [Defining a Command](#defining-a-command)
  - [Implementing a Command Handler](#implementing-a-command-handler)
  - [Defining a Query](#defining-a-query)
  - [Implementing a Query Handler](#implementing-a-query-handler)
  - [Creating a Pipeline Behavior](#creating-a-pipeline-behavior-example)
  - [Using Attributes](#using-attributes-example)
- [Best Practices](#best-practices)
- [FAQs](#faqs)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction

**CQRSharp** is a lightweight, attribute-driven Command Query Responsibility Segregation (CQRS) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns using attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To begin using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

## Commands and Command Handlers

### Commands

Commands represent operations that modify the state of the system. They implement the `ICommand` interface.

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

Understanding service lifetimes is crucial for the correct functioning of your application.

#### Handlers

- **ICommandHandler<TCommand>**: Registered as **Transient**.
- **IQueryHandler<TQuery, TResult>**: Registered as **Transient**.

Handlers are stateless and are created each time they are requested.

#### Dispatcher

- **IDispatcher**: Registered as **Singleton**.

The dispatcher is shared across the application's lifetime.

#### Pipeline Behaviors

- **IPipelineBehavior<TRequest, TResult>**: Registered as **Transient**.

Pipeline behaviors are stateless and are created each time they are requested in the pipeline.

#### Attributes

Attributes are not registered with the dependency injection container because they are instantiated via reflection. However, they receive an `IServiceProvider` parameter in their methods, which can be used to resolve services.

### Important Warnings

- **Avoid Injecting Scoped or Transient Services into Singletons**: Injecting a scoped or transient service into a singleton can lead to capturing a service instance beyond its intended lifetime, causing unintended behavior or memory leaks.
  
  **Example of Incorrect Usage**:

  ```csharp
  public class SingletonService
  {
      private readonly IScopedService _scopedService;

      public SingletonService(IScopedService scopedService)
      {
          _scopedService = scopedService; // This can cause issues
      }
  }
  ```

- **Do Not Resolve Scoped Services from the Root IServiceProvider**: Always create a scope when resolving scoped services to ensure proper disposal and lifetime management.

  **Incorrect Usage**:

  ```csharp
  // Avoid resolving scoped services from the root provider
  var scopedService = serviceProvider.GetService<IScopedService>();
  ```

  **Correct Usage**:

  ```csharp
  using (var scope = serviceProvider.CreateScope())
  {
      var scopedService = scope.ServiceProvider.GetService<IScopedService>();
      // Use scopedService within this scope
  }
  ```

- **Manage Lifetimes Appropriately**: Services should depend on other services with the same or shorter lifetime.

  **Example**:

  - A transient service can depend on singleton, scoped, or other transient services.
  - A singleton service should not depend on scoped or transient services.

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
public class RegisterUserCommand : ICommand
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

Pass all relevant assemblies to the `AddDispatcher` method.

```csharp
services.AddDispatcher(Assembly.GetExecutingAssembly(), typeof(SomeOtherType).Assembly);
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
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(FirstBehavior<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(SecondBehavior<,>));
// FirstBehavior will be executed before SecondBehavior
```

### Are attributes and pipeline behaviors mutually exclusive?

No, attributes and pipeline behaviors serve different purposes and can be used together. Attributes are applied to specific commands or queries, while pipeline behaviors are applied globally to all commands and queries.

---