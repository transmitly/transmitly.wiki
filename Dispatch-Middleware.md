# Dispatch Middleware
`BuildClient()` composes registered dispatch middlewares into a pipeline. Each middleware receives a `DispatchMiddlewareContext` and may invoke the next delegate to continue the chain. Middlewares run in registration order and can short-circuit dispatching by omitting a call to `next`.

## Example
Short-circuit all middleware calls in the chain. This can be useful to prevent provider dispatch due to a business requirement.

```csharp
private sealed class ShortCircuitMiddleware : IDispatchMiddleware
{
	public Task<IReadOnlyCollection<IDispatchResult?>> InvokeAsync(DispatchMiddlewareContext ctx, Func<DispatchMiddlewareContext, Task<IReadOnlyCollection<IDispatchResult?>>> next)
	{
		IReadOnlyCollection<IDispatchResult?> results = [new DispatchResult(CommunicationsStatus.Success("CustomMiddleware", "short"))];
		return Task.FromResult(results);
	}
}

// Registration
builder.AddDispatchMiddleware(new ShortCircuitMiddleware());
```


[More examples via unit tests](https://github.com/transmitly/transmitly/blob/8bf17cd568481ea02911a9ac13f68e37fc01bb19/test/Transmitly.Tests/DispatchMiddlewareTests.cs#L1)
