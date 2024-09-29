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
                _ = pipelineTask();
                return default;
                //Since this is fire and forget, return default, as the result will not be awaited.
            }
            else
            {
                //Synchronous execution - await the pipeline.
                return await pipelineTask();
            }
```

Asynchronous run modes always return a default type in the Dispatcher handling method - for obvious reasons. In order to retrieve the result of queries running in asynchronous mode, you must subscribe to the QueryCompleted event. All major events in the library are managed via the EventManager `singleton`:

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