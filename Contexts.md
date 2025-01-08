## Overview

Within CQRSharp, **contexts** are used to store metadata and environmental information about a command or query—like `RequestId`, `UserId`, and any additional custom fields (lazy-loaded properties, external service identifiers, etc.). The library ensures that **every** request (command or query) carries a context object, allowing your application to gather and use contextual data without polluting the core logic of your handlers.

## Default Context

By default, the library ships with:

- A non-generic `RequestBase` class (and its children `CommandBase` and `QueryBase<TResult>`).  
- A simple `RequestContextBase` class implementing `IRequestContext`, which holds only `RequestId` and `UserId`.  

When no custom context is provided, **all** requests use an instance of `RequestContextBase`, populated by a built-in `DefaultRequestContextFactory`. This keeps the library’s usage straightforward if your system does not require specialized context data.

## Customizing Context

### 1. Creating a Custom Context

If you want to store extra properties—such as a Discord guild ID, tenant ID, or lazy-loaded user profile—simply define a new class that implements `IRequestContext`. For instance:

```csharp
using CQRSharp.Data.Context;

public class MyCustomContext : IRequestContext
{
    public string? RequestId { get; set; }
    public string? UserId { get; set; }

    // Example of a custom field
    public string? DiscordGuildId { get; set; }

    // Example of a lazy-loaded property
    private Lazy<SomeExternalData> _lazyData = new(() =>
    {
        // Insert logic to fetch from a REST API or database
        return new SomeExternalData("fetched from external source");
    });

    public SomeExternalData ExternalData => _lazyData.Value;
}
```

### 2. Registering a Custom Context Factory

Your custom context still needs to be **constructed** whenever a request runs. To do that, you can implement `IRequestContextFactory`:

```csharp
using CQRSharp.Core.Factories;
using CQRSharp.Interfaces.Markers.Request;
using CQRSharp.Data.Context;

public class MyCustomContextFactory : IRequestContextFactory
{
    public IRequestContext CreateContext(IRequest request)
    {
        // You can read properties off `request` if you want to generate IDs
        // or do advanced logic. For example:
        var requestId = Guid.NewGuid().ToString();
        var userId    = "User123"; // or maybe from a claims principal, etc.

        return new MyCustomContext
        {
            RequestId      = requestId,
            UserId         = userId,
            DiscordGuildId = "someGuildId"
        };
    }
}
```

Finally, **register** your custom factory in `Startup.cs` or wherever you configure your dependency injection:

```csharp
services
    .AddCqrs(options => 
    {
        // Configure your dispatcher here if needed
        options.RunMode = CQRSharp.Core.Options.Enums.RunMode.Sync;
    }, typeof(Startup).Assembly)
    .AddTransient<IRequestContextFactory, CustomRequestContextFactory>();; // This is the key line. Ensure that this is present AFTER AddCqrs, to override default context factory.
```

Once registered, **all** requests that do **not** already have a context will be assigned a `MyCustomContext` at runtime.

### 3. Accessing Custom Context in Handlers (Casting vs. Typed)

#### (A) If You’re Using Non-Typed Commands/Queries

When using the library’s **original** base types (`CommandBase` or `QueryBase<TResult>`), your request classes only expose `IRequestContext Context`. If you have a custom context with extra properties, you can safely cast it inside your handler:

```csharp
public class CreateUserCommand : CommandBase
{
    public string UserName { get; set; }
    public string Password { get; set; }
}

public class CreateUserHandler : ICommandHandler<CreateUserCommand>
{
    public Task<CommandResult> Handle(CreateUserCommand command, CancellationToken token)
    {
        // cast to your custom context type if you need to access custom fields
        if (command.Context is MyCustomContext customCtx)
        {
            string? discordGuild = customCtx.DiscordGuildId;
            // ...
        }

        // main logic here
        return Task.FromResult(CommandResult.Success);
    }
}
```

This approach **works** but requires a cast whenever you want to access custom properties.

#### (B) If You’re Using Typed Commands/Queries

To avoid casting entirely, you can use the new **generic** command/query base classes:  
- `CommandBase<TContext = RequestContextBase>`  
- `QueryBase<TResult, TContext = RequestContextBase>`  

These classes allow you to specify a **custom context type** as a generic type parameter while **defaulting** to your original `RequestContextBase` if you do not need anything special.

**Example**:

```csharp
using CQRSharp.Interfaces.Markers.Command;

public class CreateUserWithDiscordContextCommand 
    : CommandBase<MyCustomContext>  // TContext = MyCustomContext
{
    public string UserName { get; set; }
    public string Password { get; set; }
}
```

Then, in your handler:

```csharp
public class CreateUserWithDiscordContextHandler 
    : ICommandHandler<CreateUserWithDiscordContextCommand>
{
    public Task<CommandResult> Handle(
        CreateUserWithDiscordContextCommand command,
        CancellationToken cancellationToken)
    {
        // Because command is typed, command.Context is automatically MyCustomContext.
        string? guildId = command.Context.DiscordGuildId;

        // proceed with your logic
        return Task.FromResult(CommandResult.Success);
    }
}
```

No casting is needed: **the compiler knows** exactly which type of context your command uses.

### 4. How the Context is Assigned

Regardless of whether you’re using typed or non-typed commands/queries, the library’s **Dispatcher** will:

1. Check if `request.Context` is already non-null.  
2. If null, the library tries to **resolve** an `IRequestContextFactory` from the DI container.  
3. If found, it calls `factory.CreateContext(request)`. If **not** found, it uses the **default** approach, creating a `RequestContextBase`.  

This all happens inside an internal method typically called `InitializeRequestContext`. The library merges your custom context with the request object behind the scenes.

### 5. Frequently Asked Questions

**Q**: *“What if I want my custom context to be ephemeral or to use ephemeral services (like an EF DbContext)?”*  
**A**: You can give your factory whatever lifetime you want (e.g., `scoped`). If your context needs ephemeral resources, the pipeline will create a new context instance per request. Just be mindful of concurrency if you share any data.

**Q**: *“Do I have to specify the typed approach for every command?”*  
**A**: **Not at all.** You can keep `CommandBase` if you have simple commands that only need the default context, and only use `CommandBase<MyCustomContext>` for commands that do need additional data. Both are supported seamlessly.

**Q**: *“What if I have multiple different custom contexts for different command categories?”*  
**A**: You can register multiple context factories **or** create a single factory that inspects the request type and returns different context objects. The `IRequestContextFactory` is free to use any logic you want when creating contexts. Another approach is to rely on typed commands so that your code is self-documenting: a `DiscordCommand` automatically gets `DiscordContext`, and a `SlackCommand` automatically gets `SlackContext`, etc.

---

## Summary

- **Context** is the mechanism by which your commands/queries carry per-request metadata.  
- The **default** is `RequestContextBase`; if that meets your needs, you can ignore all the advanced stuff!  
- For **custom** needs, implement your own `IRequestContext` and `IRequestContextFactory`, then call `services.AddRequestContextFactory<YourFactory>` in your DI setup.  
- **Typed** commands and queries (`CommandBase<TContext>`, `QueryBase<TResult, TContext>`) let you access custom properties in your handler without casting. If you prefer not to alter your commands, you can still do a cast.  

**With these features, you have total control** over how your request context is generated, allowing you to add user-specific data, lazy-loaded external resources, or any domain-specific info you need inside your handlers.

---

> **Need more help?**  
> Feel free to open a discussion or issue on our GitHub repo, or contact the maintainers for support in implementing custom contexts for your unique use case!