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

## Runmodes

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

#### Background Task Queue (Internal)

> **Note:** The Background Task Queue powers **asynchronous** run‑mode under the hood. You do not need to interact with it directly—simply configure your Dispatcher via `AddCqrs`, and the queue will be used automatically when `RunMode.Async` is selected.

---

##### Configuration via `DispatcherOptions`

When you call:
```csharp
services.AddCqrs(opts =>
{
    opts.RunMode = RunMode.Async;
});
```
the library registers a `BackgroundTaskQueue` and its consumer(s) for you. You can further customize the queue behavior by configuring `BackgroundTaskQueueOptions` in DI:

```csharp
services.Configure<BackgroundTaskQueueOptions>(opts =>
{
    // Bound the queue to 500 items; full queue will drop oldest entries.
    opts.Capacity = 500;
    opts.FullMode = BoundedChannelFullMode.DropOldest;

    // Control how many work items each consumer processes per batch.
    opts.DequeueBatchSize = 50;

    // Register callbacks for observability (optional).
    opts.OnTaskEnqueued = args =>
        Console.WriteLine($"[Queue] Enqueued work item #{args.SequenceNumber}");
    opts.OnTaskRejected = args =>
        Console.WriteLine($"[Queue] Rejected #{args.SequenceNumber} via {args.Policy}");
});
```

| Option                  | Description                                                                                                         | Default                    |
|-------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------|
| **Capacity**            | Maximum number of pending tasks. `≤ 0` ⇒ **unbounded**.                                                             | `0`                        |
| **FullMode**            | Policy when capacity is reached:  
&nbsp;&nbsp;• `Wait` ⇒ block until space is available  
&nbsp;&nbsp;• `DropOldest` ⇒ remove the oldest item  
&nbsp;&nbsp;• `DropNewest`|`DropWrite` ⇒ drop the incoming item immediately              | `Wait`                     |
| **DequeueBatchSize**    | Number of items a consumer pulls per loop. `≤ 0` ⇒ drain until empty.                                                | `0`                        |
| **OnTaskEnqueued**      | `Action<TaskEnqueuedEventArgs>` invoked after each successful enqueue.                                               | _null_                     |
| **OnTaskRejected**      | `Action<TaskRejectedEventArgs>` invoked whenever an item is dropped (per policy).                                    | _null_                     |

---

##### How It Works

1. **Enqueuing**  
   - When you dispatch in **Async** mode, the dispatcher calls `QueueBackgroundWorkItemAsync(...)`.  
   - Internally, each work item is wrapped with a sequence number (for tracing).  
   - If the queue is bounded and full, the configured `FullMode` is applied (e.g. drop oldest, wait, or reject).

2. **Metrics & Callbacks**  
   - The queue exposes counters:  
     - `TotalItemsEnqueued` (all attempts),  
     - `TotalDroppedNewest`,  
     - `TotalDroppedOldest`.  
   - If you’ve supplied `OnTaskEnqueued` or `OnTaskRejected` callbacks, they will fire here, enabling integration with your logging or telemetry.

3. **Consumption**  
   - A hosted service (`BackgroundTaskQueueConsumer`) automatically spins up one or more consumers (default: one per logical processor).  
   - Each consumer loops, reading up to `DequeueBatchSize` items at a time, and dispatches each work item onto the .NET thread pool.  
   - Any exceptions thrown by your work delegate are logged, but will not crash the consumer loop.

---

##### When to Tweak These Settings

- **High‑throughput scenarios:**  
  Bounded queues with `DropOldest` can help you shed excess load gracefully.  
- **Resource‑constrained environments:**  
  Lower `Capacity` and smaller `DequeueBatchSize` to limit concurrency.  
- **Observability & debugging:**  
  Use the provided callbacks to tie queue events into Prometheus, Application Insights, or your preferred logging system.

---

## NotificationDispatcher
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