# Introduction

The **Dispatcher** serves as the central component of the library, managing the dispatching and queuing of commands as well as invoking their associated handlers. It implements the `IDispatcher` interface and follows the **singleton** design pattern.

Among the typical request `Dispatcher/IDispatcher`, there is a notification system fully supported by the library. Please refer to other sections of the wiki to learn more about notification systems.

---

## Dependency Injection (DI) Integration

The Dispatcher is registered in the DI container via the `AddCqrs` method as follows:

```csharp
services.AddCqrs(options =>
{
    // Configure the run mode (Sync or Async)
    options.RunMode = RunMode.Sync;
});
```

To utilize the Dispatcher within your classes, inject it through constructor dependency injection. It is important to avoid resolving the Dispatcher from the root `IServiceProvider` directly and to carefully consider the lifetime of your services:

```csharp
public class ExampleClass(IDispatcher dispatcher)
{
    public async Task DoSomething()
    {
        var exampleCommand = new ExampleCommand()
        {
            exampleData = "EXAMPLE"
        };

        await dispatcher.ExecuteCommand(exampleCommand, CancellationToken.None);
    }
}
```

---

## Handling Asynchronous Run Modes

The Dispatcher supports two primary run modes:

### 1. Synchronous Mode
In synchronous mode, the Dispatcher completely blocks the current thread until command execution is finished. Execution is awaited inline, ensuring the Dispatcher resumes only after the command handling concludes:

```cs
CommandResult commandResult = await dispatcher.ExecuteCommand(myCommand);
```

### 2. Asynchronous Mode
In asynchronous mode, requests are handed off to a background execution queue (`BackgroundTaskQueue`). This enables non-blocking operation, improving scalability and responsiveness.

#### Retrieving Results in Asynchronous Mode

When using asynchronous mode, two primary mechanisms exist to retrieve command results:

##### TaskCompletionSource (TCS)
The `ExecuteCommand` method internally creates a `TaskCompletionSource<CommandResult>` as a placeholder for the result of the asynchronous execution. The caller receives a task that completes once the command execution concludes, allowing for standard asynchronous handling:

```csharp
CommandResult commandResult = await dispatcher.ExecuteCommand(myCommand);
```

##### NotificationDispatcher
Every dispatched command or query emits notifications upon initiation and completion. Commands specifically emit four notifications:

- `QueryInitiatedNotification<TResult>`
- `QueryCompletedNotification<TResult>`
- `CommandInitiatedNotification`
- `CommandCompletedNotification`

You can subscribe to these notifications using the notification dispatcher pattern:

```csharp
public class OnCommandCompletedHandler : INotificationHandler<CommandCompletedNotification>
{
    public Task Handle(CommandCompletedNotification notification, CancellationToken cancellationToken)
    {
        // Handle the command completion notification
        Console.WriteLine($"{notification.CommandName} finished with result: {notification.Result}");
        return Task.CompletedTask;
    }
}
```

---