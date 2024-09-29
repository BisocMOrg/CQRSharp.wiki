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