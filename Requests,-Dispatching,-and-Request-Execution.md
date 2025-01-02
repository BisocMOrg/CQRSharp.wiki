---

## Overview

This wiki page provides an in-depth overview of how the library handles the dispatching and execution of commands and queries, including:
- Request lifecycle and context
- Command and query execution
- Background task queue for asynchronous operations
- Synchronization (sync) vs. asynchronization (async) modes
- Retrieving results from asynchronous operations

---

## Requests, Commands, and Queries

### Requests
All request types—commands and queries—inherit from `RequestBase`, which implements the `IRequest` interface. This interface enforces that every request carries a context object (`IRequestContext`). The context holds metadata such as a unique Request ID and the User ID (if applicable). You may read up on more information regarding the contexts and how they work in other sections of the wiki.

```csharp
public interface IRequest
{
    IRequestContext? Context { get; set; }
}

public abstract class RequestBase : IRequest
{
    public IRequestContext? Context { get; set; }
}
```

By default, if no custom context factory is provided, the library will use a fallback context that only contains the `RequestId` and `UserId` strings.

---

### Commands
Commands are operations that do **not** return a meaningful data object (though they do have a result status). To make one, implement the `ICommand` interface or inherit from `CommandBase`. A command typically represents an intention to perform some change in the system.

```csharp
public interface ICommand : IRequest
{
    // Marker interface
}

public abstract class CommandBase : CommandBase<RequestContextBase>
{
    // Concrete command base pinned to RequestContextBase for convenience
}
```

Commands always return a `CommandResult` which can be either `Success` or `Fail`. Further metadata (e.g., error messages) can be added by modifying the `CommandResult` struct to suit your needs.

---

### Queries
Queries **do** expect a typed result and must implement `IQuery<TResult>` or inherit from one of the `QueryBase` classes. Queries are designed to retrieve data or perform read-only operations.

```csharp
public interface IQuery<TResult> : IRequest
{
    // Marker interface
}

public abstract class QueryBase<TResult> : QueryBase<TResult, RequestContextBase>
{
    // Concrete base pinned to RequestContextBase
}
```

Queries return an instance of `TResult`, which you define in your query/handler.

---

## Dispatching Requests

Requests are dispatched through the `IDispatcher` interface. The dispatcher is responsible for:
1. Looking up the correct handler (command handler or query handler) from the `IHandlerRegistry`.
2. Orchestrating pipeline behaviors and interceptors.
3. Managing synchronous or asynchronous execution modes.
4. Publishing notifications around request initiation and completion.

### How Dispatching Works

1. **Dispatcher Locates a Handler**  
   The dispatcher uses the `IHandlerRegistry` to find a registered handler type for the request. If none is found, it throws an exception.

2. **Pipeline Execution**  
   All globally registered pipeline behaviors run in a chain around the handler call. You can add or remove pipeline behaviors for cross-cutting concerns (e.g., logging, retry, rate-limiting, timeouts).

3. **Handler Invocation**  
   The dispatcher calls the handler’s `Handle(...)` method with the request and a `CancellationToken`, returning a `CommandResult` (for commands) or `TResult` (for queries).

4. **Notifications**  
   Before and after execution, the dispatcher publishes notifications (e.g., `CommandInitiatedNotification`, `CommandCompletedNotification`) so interested consumers can respond.

---

## Execution Modes

### Synchronous (Default)
By default, the dispatcher uses **synchronous** execution (`RunMode.Sync`), meaning the caller awaits the result or completion of the request directly:
- **Commands** block until their `CommandResult` is obtained (`Success` or `Fail`).
- **Queries** block until the `TResult` is obtained.

Synchronous mode is typical for scenarios where you need an immediate response or when the order of operations must be preserved (e.g., a CLI).

```csharp
// Example: Sync execution
var command = new UpdateUserProfileCommand(...);
await dispatcher.ExecuteCommand(command);

// Synchronous query 
var query = new GetUserProfileQuery(...);
var result = await dispatcher.ExecuteQuery<UserProfile>(query);
```

---

### Asynchronous
When `DispatcherOptions.RunMode` is set to `RunMode.Async`, commands and queries are *fire-and-forget* by default. In this mode, the library posts the request as a work item to the **Background Task Queue**, and the dispatcher immediately returns.

- **Commands** in async mode return immediately from the `ExecuteCommand()` call. You must rely on `CommandCompletedNotification` to observe the result.
- **Queries** in async mode *also* return immediately. The `ExecuteQuery<TResult>` method returns `default(TResult)`. To get the actual data, you must subscribe to the `QueryCompletedNotification<TResult>`.

> **Important:** Asynchronous mode improves throughput and concurrency by decoupling the caller from the operation’s completion. However, you must handle result retrieval via notifications or another event-driven mechanism.

```csharp
// Example: Async mode
options.RunMode = RunMode.Async;
await dispatcher.ExecuteCommand(new UpdateUserProfileCommand(...));
// The method returns instantly, even if the command hasn't actually finished.

await dispatcher.ExecuteQuery<UserProfile>(new GetUserProfileQuery(...));
// Also returns immediately with default(UserProfile). The real result is published via a notification.
```

---

## Background Task Queue

### Overview
When running in asynchronous mode, the dispatcher posts your request (command or query) to a **bounded queue**, provided by the `IBackgroundTaskQueue` interface. The library’s default implementation uses .NET channels.

```csharp
public interface IBackgroundTaskQueue
{
    void QueueBackgroundWorkItem(Func<CancellationToken, Task> workItem);
    Task<Func<CancellationToken, Task>> DequeueAsync(CancellationToken cancellationToken);
}
```

1. **Queueing** – The dispatcher enqueues a work item that encapsulates your request logic.
2. **Background Service** – A hosted service (the `BackgroundTaskService`) continuously dequeues pending tasks and executes them in the background. 

This mechanism ensures the main thread is not blocked. It also supports concurrency (multiple items may execute in parallel, depending on runtime behavior).

### Configuration
By default, the capacity for queued work items is 100. You can pass a different capacity to the constructor of `BackgroundTaskQueue` if needed:

```csharp
services.AddSingleton<IBackgroundTaskQueue>(_ => new BackgroundTaskQueue(capacity: 200));
```

---

## Retrieving Results for Asynchronous Operations

Since the `dispatcher` returns immediately in **async** mode, you must rely on the **notification** system to learn the outcome.

### Command Results
Commands in async mode do not block. Instead:
1. Dispatcher enqueues the command to the background queue.
2. The background worker picks up the command, executes it, and finally publishes a `CommandCompletedNotification`.
3. **Subscribe** to `INotificationHandler<CommandCompletedNotification>` in your service container:

```csharp
public class OnCommandCompletedHandler 
    : INotificationHandler<CommandCompletedNotification>
{
    public Task Handle(CommandCompletedNotification notification, 
                       CancellationToken cancellationToken)
    {
        // Example: log the command result or update external systems.
        Console.WriteLine($"{notification.CommandName} finished with {notification.Result}");
        return Task.CompletedTask;
    }
}
```

### Query Results
Queries in async mode also post to the queue and do not return the data directly. Instead:
1. The query runs in the background.
2. The system publishes a `QueryCompletedNotification<TResult>` once finished.
3. Your code or another service can subscribe to `INotificationHandler<QueryCompletedNotification<TResult>>`:

```csharp
public class OnQueryCompletedHandler 
    : INotificationHandler<QueryCompletedNotification<UserProfile>>
{
    public Task Handle(QueryCompletedNotification<UserProfile> notification,
                       CancellationToken cancellationToken)
    {
        var data = (UserProfile?)notification.Result; // cast to the expected type.
        Console.WriteLine($"Query {notification.QueryName} completed, result: {data}");
        return Task.CompletedTask;
    }
}
```

*That is how you retrieve the actual query result.*

---

## Example Usage

### 1. Define Your Command and Handler

```csharp
public class CreateUserCommand : CommandBase
{
    public string Name { get; set; } = default!;
    public string Password { get; set; } = default!;
}

public class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public async Task<CommandResult> Handle(CreateUserCommand command, 
                                            CancellationToken cancellationToken)
    {
        // Insert user creation logic, like saving to the database.
        // ...
        return CommandResult.Success;
    }
}
```

### 2. Dispatch the Command

```csharp
// Assume you have an instance of IDispatcher named 'dispatcher'

// Synchronous
await dispatcher.ExecuteCommand(new CreateUserCommand 
{
    Name = "John Doe",
    Password = "pa$$w0rd"
});

// Asynchronous
options.RunMode = RunMode.Async;
await dispatcher.ExecuteCommand(new CreateUserCommand 
{
    Name = "Jane Doe",
    Password = "p@$$123"
});
// Immediately returns; result published by CommandCompletedNotification.
```

---