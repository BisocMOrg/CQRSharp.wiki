## Commands and Command Handlers

### Commands

Commands represent operations that modify the state of the system. They inherit from `CommandBase`.

```csharp
public class CreateUserCommand : CommandBase
{
    public string Username { get; set; }
    public string Email { get; set; }
}
```

### Command Handlers

Command handlers process commands. They implement the `ICommandHandler<TCommand>` interface.

```csharp
public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public Task<CommandResult> Handle(CreateUserCommand command, CancellationToken cancellationToken)
    {
        // Command handling logic
        return Task.FromResult(CommandResult.Success);
    }
}
```

---

## Queries and Query Handlers

### Queries

Queries retrieve data without modifying the system's state. They inherit from `QueryBase<TResult>`.

```csharp
public class GetUserByIdQuery : QueryBase<UserDto>
{
    public Guid UserId { get; set; }
}
```

### Query Handlers

Query handlers process queries. They implement the `IQueryHandler<TQuery, TResult>` interface.

```csharp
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

await dispatcher.ExecuteCommand(createUserCommand);
```

### Executing Queries

```csharp
var getUserQuery = new GetUserByIdQuery
{
    UserId = Guid.NewGuid()
};

UserDto user = await dispatcher.ExecuteQuery(getUserQuery);
```

---