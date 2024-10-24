# Rate Limiting Package Documentation

## Introduction

The Rate Limiting package provides a robust and flexible mechanism to control the rate at which commands and queries are executed within the CQRS framework. It ensures that your application can handle high throughput while preventing overload and abuse by limiting the number of requests per user or globally.

This documentation will guide you through the installation, configuration, usage, and customization of the Rate Limiting package.

## Installation

To install the Rate Limiting package, you can use the NuGet package manager:

```bash
Install-Package CQRSharp.RateLimiting
```

Or via the .NET CLI:

```bash
dotnet add package CQRSharp.RateLimiting
```

---

## Usage

### Configuring Rate Limiting

To enable rate limiting in your application, you need to configure the rate limiting options and register the necessary services.

First, define your rate limiting options:

```csharp
using CQRSharp.RateLimiting.Options;
using CQRSharp.RateLimiting.Enums;

var rateLimiterOptions = new RateLimiterOptions
{
    MaxTokens = 100,                // Maximum number of tokens per bucket
    ReplenishRatePerSecond = 10,    // Tokens replenished per second
    Scope = RateLimitScope.PerUser  // Scope of rate limiting
};
```

Then, register the rate limiter and related services in your `Startup.cs` or `Program.cs`:

```csharp
using CQRSharp.RateLimiting.Extensions;

public void ConfigureServices(IServiceCollection services)
{
    // Other service registrations...

    services.AddRateLimiting<MyUserIdentifierFactory>(options =>
    {
        options.MaxTokens = 100;
        options.ReplenishRatePerSecond = 10;
        options.Scope = RateLimitScope.PerUser;
    });

    // Other service registrations...
}
```

Implement the `IUserIdentifierFactory` interface to provide user identifiers for rate limiting:

```csharp
using CQRSharp.Interfaces;

public class MyUserIdentifierFactory : IUserIdentifierFactory
{
    public string GetIdentifier(RequestBase request)
    {
        // Logic to extract user identifier from the request
        return request.UserId; // Assuming RequestBase has a UserId property
    }
}
```

### Applying Rate Limiting to Commands and Queries

The rate limiting behavior is applied automatically to all commands and queries processed by the dispatcher. You can exempt specific requests from rate limiting by decorating them with the `[PipelineExemption]` attribute:

```csharp
using CQRSharp.Core.Pipeline.Attributes;
using CQRSharp.RateLimiting.Behaviors;

// Exempt this command from the RateLimitingBehavior
[PipelineExemption(typeof(RateLimitingBehavior<,>))]
public class SpecialCommand : ICommand
{
    // Command properties and methods
}
```

---

## RateLimiter Class

### Design and Architecture

The `RateLimiter` class implements a token bucket algorithm to control the rate of requests. It maintains a dictionary of token buckets, each associated with a key representing the user or the combination of user and command name, depending on the scope.

Key components:

- **TokenBucket**: Represents a single token bucket with a defined capacity and refill rate.
- **RateLimitScope**: Enum specifying the scope of rate limiting (PerUser, PerCommand, Global).
- **UserCommandKey**: Used as a key in the dictionary when rate limiting is per command.

### Thread Safety

The `RateLimiter` is designed to be thread-safe:

- Uses a `ConcurrentDictionary` to store token buckets.
- The `TokenBucket` class uses locks (`lock` statements) to synchronize token consumption and refilling.
- Interlocked operations are used where appropriate to ensure atomicity.

---

## Customization

You can customize the rate limiting behavior according to your application's needs:

- **Adjusting Options**: Modify `MaxTokens`, `ReplenishRatePerSecond`, and `Scope` in `RateLimiterOptions`.
- **Per-Request Control**: Implement custom logic in `IUserIdentifierFactory` to control rate limiting on a per-request basis.
- **Pipeline Exemptions**: Use the `[PipelineExemption]` attribute to exempt certain requests from rate limiting.

---

## Examples

### Example 1: Simple Rate Limiting per User

```csharp
// In Startup.cs
services.AddRateLimiting<MyUserIdentifierFactory>(options =>
{
    options.MaxTokens = 50;                 // Allow 50 requests
    options.ReplenishRatePerSecond = 5;     // Refill 5 tokens per second
    options.Scope = RateLimitScope.PerUser; // Rate limit per user
});
```

### Example 2: Exempting a Command from Rate Limiting

```csharp
[PipelineExemption(typeof(RateLimitingBehavior<,>))]
public class PublicStatusQuery : IQuery<StatusResult>
{
    // Query implementation
}
```

### Example 3: Custom User Identifier Factory

```csharp
public class CustomUserIdentifierFactory : IUserIdentifierFactory
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public CustomUserIdentifierFactory(IHttpContextAccessor httpContextAccessor)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public string GetIdentifier(RequestBase request)
    {
        // Extract user identifier from HTTP context
        return _httpContextAccessor.HttpContext.User.Identity.Name;
    }
}
```