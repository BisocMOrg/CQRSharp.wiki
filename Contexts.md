# Introduction
All requests within the CQRSharp framework have a context attached to them. This context is mandatory, and will be created no matter what. The consuming user has the option to cusomize the type of the context, the creation pipeline and the data transferred within the context.

## Creating Custom Contexts
All contexts are created via any concrete implementation of the `IRequestContextFactory`. Upon request execution, the dispatcher identifies the correct type of the context that is used for that specific request instance, and uses the relevant concrete implementation of `IRequestContextFactory` to generate the context, according to the define logic.

Below is the default implementation:
```cs
using CQRSharp.Shared.Core.Data.Interfaces.Context;
using CQRSharp.Shared.Core.Data.Interfaces.Markers.Request;

namespace CQRSharp.Core.Factories;

/// <summary>
///     Provides a default implementation of the <see cref="IRequestContextFactory" /> interface.
///     Used to create instances of <see cref="RequestContextBase" /> with default values for request and user IDs
///     when no custom factories are registered.
/// </summary>
public class DefaultRequestContextFactory : IRequestContextFactory
{
    /// <inheritdoc />
    public RequestContextBase CreateContext(IRequest request)
    {
        //Return a default instance of RequestContextBase
        return new RequestContextBase();
    }
}
```

## Best Practices
Currently, all request types do support direct data transfer within the class type itself. However, in asynchronous applications, it is not quite recommended. It is far more optimal to create transient contexts that are carried by requests, with components incorporated within them, alongside lazy loading for bigger requests, or requests that are particularly heavy.