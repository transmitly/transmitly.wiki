# Logging
Transmitly includes a lightweight, dependency-free logging abstraction in `Transmitly.Logging`.

The goal is to make Transmitly and Transmitly extensions observable without forcing the core package to depend on a specific logging framework such as `Microsoft.Extensions.Logging`, Serilog, NLog, Datadog, or Application Insights.

This page covers:
- enabling logging
- the public logging contract
- how logging flows through Transmitly runtime components
- how to write logging-aware extensions
- how to build an adapter for your preferred logging stack

---

## Enable Logging

Call `AddLogging(...)` on `CommunicationsClientBuilder`:

```csharp
var client = new CommunicationsClientBuilder()
    .AddLogging()
    .BuildClient();
```

Behavior:
- If `AddLogging()` is not called, Transmitly uses a null logger factory and emits nothing.
- If `AddLogging()` is called without options, Transmitly uses the built-in console logger.
- If `AddLogging(options => ...)` is used with a custom `LoggerFactory`, that factory is used instead.

Example with a custom factory:

```csharp
var client = new CommunicationsClientBuilder()
    .AddLogging(options =>
    {
        options.MinimumLevel = LogLevel.Debug;
        options.LoggerFactory = new MyCustomLoggerFactory();
    })
    .BuildClient();
```

---

## Public API

The public logging contract lives in `Transmitly.Logging`:

- `ILoggerFactory`
- `ILogger`
- `LogEntry`
- `LogLevel`
- `LoggingOptions`
- `LoggerExtensions`

---

## Log Entry Model

`LogEntry` is a structured log payload with:
- timestamp
- severity level
- category
- event name
- message
- exception
- structured properties
- `TraceId`
- `SpanId`
- `TraceFlags`
- `TraceState`

This shape is intentionally friendly to OpenTelemetry-style logging pipelines.

Transmitly does not export directly to OpenTelemetry from the core package. Instead, it captures the correlation data needed so an adapter can forward it into an OTEL-compatible sink.

---

## Minimum Level Filtering

`AddLogging` applies a minimum-level filter before log entries reach the configured logger implementation.

Example:

```csharp
builder.AddLogging(options =>
{
    options.MinimumLevel = LogLevel.Warning;
    options.LoggerFactory = new MyCustomLoggerFactory();
});
```

In this example:
- `Trace`, `Debug`, and `Information` are suppressed
- `Warning`, `Error`, and `Critical` are allowed through

Transmitly also defers structured property creation for the overloads that accept a state object and property factory, so property dictionaries are not allocated when the level is disabled.

---

## Built-In Behavior

When `AddLogging()` is called with no custom factory:
- the core package uses a built-in console logger
- informational and lower logs go to `Console.WriteLine`
- warning and higher logs go to `Console.Error.WriteLine`

This is intended as a usable default for development and diagnostics, not as the only production logging option.

---

## Runtime Coverage

Logging is available across the Transmitly execution pipeline, including:
- client creation
- dispatch start and completion
- pipeline lookup
- identity resolution
- identity profile enrichment
- recipient context creation
- content model enrichment
- strategy dispatch
- channel rendering
- provider dispatch
- delivery report dispatch
- dispatch middleware execution

---

## Accessing Logging From Extensions

Transmitly passes `ILoggerFactory` through the main execution contexts.

Examples:
- `ICreateCommunicationsClientContext.LoggerFactory`
- `IDispatchCommunicationContext.LoggerFactory`
- `DispatchMiddlewareContext.LoggerFactory`
- `IInternalDispatchCommunicationContext.LoggerFactory`

This allows middleware, strategies, and runtime components to create category-specific loggers on demand.

Example from dispatch middleware:

```csharp
public sealed class AuditMiddleware : IDispatchMiddleware
{
    public Task<IReadOnlyCollection<IDispatchResult?>> InvokeAsync(
        DispatchMiddlewareContext context,
        Func<DispatchMiddlewareContext, Task<IReadOnlyCollection<IDispatchResult?>>> next)
    {
        context.LoggerFactory
            .CreateLogger<AuditMiddleware>()
            .LogInformation(
                "audit.middleware",
                "Audit middleware invoked.",
                new Dictionary<string, object?>
                {
                    ["pipelineIntent"] = context.Context.PipelineIntent,
                    ["channelCount"] = context.Provider.Channels.Count
                });

        return next(context);
    }
}
```

---

## Constructor Injection For Extensions

Transmitly also supports logger factory injection for Transmitly-activated extensions.

Examples include:
- channel provider dispatchers
- content model enrichers
- platform identity resolvers
- platform identity profile enrichers
- delivery report adaptors

Example:

```csharp
public sealed class CustomDispatcher(ILoggerFactory loggerFactory) : IChannelProviderDispatcher<MyCommunication>
{
    private readonly ILogger _logger = loggerFactory.CreateLogger<CustomDispatcher>();

    public Task<IReadOnlyCollection<IDispatchResult?>> DispatchAsync(
        MyCommunication communication,
        IDispatchCommunicationContext context,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation(
            "provider.custom.dispatch",
            "Dispatching custom communication.");

        return Task.FromResult<IReadOnlyCollection<IDispatchResult?>>(
            [new DispatchResult(CommunicationsStatus.Success("custom"))]);
    }
}
```

For non-DI Transmitly activations, the framework will pass `ILoggerFactory` when the target constructor supports it.

---

## Building a Logging Adapter

To integrate Transmitly with another logging stack, implement `ILoggerFactory` and `ILogger`.

Example skeleton:

```csharp
using Transmitly.Logging;

public sealed class MyCustomLoggerFactory : ILoggerFactory
{
    public ILogger CreateLogger(string categoryName)
    {
        return new MyCustomLogger(categoryName);
    }
}

public sealed class MyCustomLogger(string categoryName) : ILogger
{
    public string CategoryName { get; } = categoryName;

    public bool IsEnabled(LogLevel level) => true;

    public void Log(LogEntry entry)
    {
        // Translate LogEntry into your actual logging framework here.
    }
}
```

A typical adapter will map:
- `LogLevel` to framework log severity
- `LogEntry.Category` to logger category/source
- `LogEntry.EventName` to event id or event name metadata
- `LogEntry.Properties` to structured log state
- `LogEntry.TraceId` / `SpanId` / `TraceFlags` / `TraceState` to tracing metadata
- `LogEntry.Exception` to the framework exception channel

---

## Recommended Usage Patterns

Prefer these patterns in custom Transmitly extensions:
- accept `ILoggerFactory` at composition or activation boundaries
- create a typed logger once and store `ILogger` in leaf services
- use stable event names
- attach structured properties for identifiers and operational context
- use the deferred property factory overloads in hot paths

Example:

```csharp
private readonly ILogger _logger;

public MyService(ILoggerFactory loggerFactory)
{
    _logger = loggerFactory.CreateLogger<MyService>();
}
```

For hot paths:

```csharp
_logger.LogDebug(
    "my.event",
    "Processing item.",
    itemId,
    static id => new Dictionary<string, object?>
    {
        ["itemId"] = id
    });
```

This avoids allocating the property dictionary when debug logging is disabled.

---

## Event Naming Guidance

Transmitly uses stable dotted event names such as:
- `dispatch.started`
- `pipeline.lookup.started`
- `provider.dispatch.completed`
- `channel.render.failed`

If you are authoring an extension, use the same style:
- lowercase
- dotted segments
- stable names that describe lifecycle events

Avoid using rendered message text as the only identifier for a log event.

---

## OpenTelemetry Readiness

The core logging contract is OTEL-ready in the following sense:
- structured fields are preserved
- correlation from `Activity.Current` is captured when available
- adapters can translate log entries to OTEL-compatible pipelines without changing core Transmitly behavior

The core package does not emit OTEL directly

---

## Summary

Use `AddLogging(...)` to enable Transmitly logging.

If you need basic output, the built-in console logger is enough.
If you need production integration, implement `Transmitly.Logging.ILoggerFactory` and bridge Transmitly into your preferred logging stack.

The result is:
- dependency-free core logging
- structured logs
- activity correlation
- coverage across Transmitly runtime and extension points
- a clean foundation for future adapter packages
