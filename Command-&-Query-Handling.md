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