# CQRSharp Wiki Documentation

Welcome to the **CQRSharp** documentation. This guide provides comprehensive information on using the CQRSharp CQRS framework in .NET applications.

---

## Introduction

**CQRSharp** is a lightweight, attribute-driven Command Query Responsibility Segregation (CQRS) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns using attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To begin using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
```
dotnet add package CQRSharp --version 1.1.4
```

or, via PM:

```
NuGet\Install-Package CQRSharp -Version 1.1.4
```

2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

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

# Commands and Command Handlers

## Basis

All commands and queries must inherit the `CommandBase` or `QueryBase` abstract classes, respectively. In turn, those inherit from the `RequestBase` class:

```csharp
    /// <summary>
    /// Base class for all requests.
    /// </summary>
    public abstract class RequestBase : IRequest
    {
        /// <summary>
        /// Unique identifier for the request.
        /// </summary>
        public Guid Id { get; } = Guid.NewGuid();
    }
```

This might be modified further in the future.

## Commands

Commands represent operations that modify the state of the system. They implement the `CommandBase` abstract class.

```csharp
using CQRSharp.Interfaces.Markers.Command;

public class CreateUserCommand : CommandBase
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```

## Command Handlers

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

# Queries and Query Handlers

## Queries

Queries retrieve data without modifying the system's state. They implement the `QueryBase<TResult>` interface.

```csharp
using CQRSharp.Interfaces.Markers.Query;

public class GetUserByIdQuery : QueryBase<UserDto>
{
    public Guid UserId { get; set; }
}
```

## Query Handlers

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

# Dispatcher

The dispatcher is responsible for sending commands and queries to their respective handlers and managing their execution.

## Sending Commands

```csharp
var createUserCommand = new CreateUserCommand
{
    Username = "john_doe",
    Email = "john@example.com"
};

await dispatcher.ExecuteCommand(createUserCommand);
```

## Executing Queries

```csharp
var getUserQuery = new GetUserByIdQuery
{
    UserId = Guid.NewGuid()
};

UserDto user = await dispatcher.ExecuteQuery(getUserQuery);
```

---

## Dependency Injection Registration

### Service Registration

Use the provided extension method to register the dispatcher, handlers, and pipeline behaviors.

```csharp
services.AddCQRS(options => {/*Option config here*/}, Assembly.GetExecutingAssembly(), /*Any other assemblies here*/);
```

All available options have extensive XML summaries written for them. Please advise the IntelliSense hover-over feature for the purpose of their functionality.

---

### Major Service Lifetimes

| **Service Type**                         | **Interface**                                  | **Lifetime**  | **Description**                                                                                                                                          |
|------------------------------------------|------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Handlers**                             | `ICommandHandler<TCommand>`                    | Transient     | Handlers are stateless and are created each time they are requested.                                                                                      |
|                                          | `IQueryHandler<TQuery, TResult>`               | Transient     | Handlers are stateless and are created each time they are requested.                                                                                      |
| **Dispatcher**                           | `IDispatcher`                                  | Singleton     | The dispatcher is shared across the application's lifetime, ensuring a single instance exists throughout the application.                                  |
| **Pipeline Behaviors**                   | `IPipelineBehavior<TRequest, TResult>`         | Transient     | Pipeline behaviors are stateless and created on each request in the pipeline.                                                                             |
| **EventManager**                         | `EventManager`                                 | Singleton     | The EventManager is shared across the application, responsible for managing events like query completion.                                                 |
| **Attributes**                           | Attributes are not registered with the DI container | N/A         | Attributes are instantiated via reflection but receive an `IServiceProvider` parameter, allowing them to resolve services within their methods.           |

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

The library can handle two run modes - synchronous and asynchronous. To configure the run mode, utilize the DI registration call:

```csharp
            services.AddCQRS(options =>
            {
                options.RunMode = RunMode.Async;
            }, Assembly.GetExecutingAssembly());
```

## Asynchronous Run Mode
This run mode indicates that the commands are not awaited, and are fire-and-forget. The Dispatcher section of the code responsible for segregating the types is built like so:

```csharp
            if (options.RunMode == RunMode.Async)
            {
                //Asynchronous execution - fire and forget.
                var task = pipelineTask();
                return default;
            }
            else
                //Synchronous execution - await the pipeline.
                await pipelineTask();
```

Asynchronous run modes always return a default value in the Dispatcher handling method - for obvious reasons. In order to retrieve the result of queries running in asynchronous mode, you must subscribe to the QueryCompleted event. All major events in the library are managed via the EventManager `singleton`:

```csharp
_eventManager.QueryCompleted += HandleQueryCompletion;

private void HandleQueryCompletion(object sender, QueryCompletedEventArgs e)
{
    Console.WriteLine($"Query {e.QueryName} completed with result: {e.Result}");
}
```

## Synchronous Run Mode

Synchronous run mode is quite intuitive - it functions as a command queue - and awaits until the current command is complete, before executing another one.

It goes without saying that you can pretty much make a custom logic wrapper for your synchronous run mode application by doing something similar to

```csharp
_ = Task.Run(async () => dispatcher.ExecuteQuery(/*args*/))
```