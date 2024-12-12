### Overview
CQRSharp uses the Dispatcher pattern to execute commands and queries. Commands typically modify the system's state and do not return a result, while queries retrieve data and return a result.

### Features
- **Command Handling:** Define custom handlers for commands by implementing `ICommandHandler<TCommand>`.
- **Query Handling:** Define custom handlers for queries by implementing `IQueryHandler<TQuery, TResult>`.
- **Async and Sync Execution Modes:** Configurable via `DispatcherOptions`.

### Example
#### Command Definition
```csharp
public class CreateUserCommand : CommandBase
{
    public string Username { get; set; }
    public string Email { get; set; }
}

public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public async Task<CommandResult> Handle(CreateUserCommand command, CancellationToken cancellationToken)
    {
        // Logic to create a user
        Console.WriteLine($"User created: {command.Username}, {command.Email}");
        return CommandResult.Success;
    }
}
```

#### Query Definition
```csharp
public class GetUserQuery : QueryBase<UserDto>
{
    public string UserId { get; set; }
}

public class GetUserQueryHandler : IQueryHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery query, CancellationToken cancellationToken)
    {
        // Logic to retrieve a user
        return new UserDto { UserId = query.UserId, Username = "JohnDoe" };
    }
}
```

#### Dispatcher Usage
```csharp
var dispatcher = serviceProvider.GetRequiredService<IDispatcher>();
await dispatcher.ExecuteCommand(new CreateUserCommand { Username = "JohnDoe", Email = "john@example.com" });
var user = await dispatcher.ExecuteQuery(new GetUserQuery { UserId = "123" });
```

---