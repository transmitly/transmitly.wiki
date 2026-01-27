# Model Resolver

Model resolvers let you inspect the current dispatch context and mutate or replace the content model before a communication is rendered.

This is useful for:
- Injecting per-tenant or per-recipient data into the model.
- Enriching the model from external sources.
- Applying channel-specific tweaks just before rendering.

DI integration is supported with `Transmitly.Microsoft.DependencyInjection`.

---

## How it works

Resolvers are invoked in two scopes:
- **PerRecipient**: Runs once per recipient before channel selection.
- **PerChannel** (default): Runs for each channel dispatch and can use `ChannelId` and `ChannelProviderId`.

Resolvers run **in order** by:
1. `Order` ascending (lowest first).
2. Registration order for resolvers with the same order (or `Order = null`).

If a resolver returns **null**, the current model is preserved and the chain continues.
If a resolver returns a **model** and `ContinueOnResolvedModel = false`, the chain stops.

---

## Registering resolvers

```csharp
var client = new CommunicationsClientBuilder()
    .AddModelResolver<MyPerRecipientResolver>(options =>
    {
        options.Scope = ModelResolverScope.PerRecipient;
        options.Order = 10;
    })
    .AddModelResolver<MyPerChannelResolver>(options =>
    {
        options.Scope = ModelResolverScope.PerChannel; // default
        options.Order = 20;
        options.Predicate = ctx => ctx.ChannelId == "email";
    })
    .BuildClient();
```

### Registration options

| Option | Default | Notes |
|---|---|---|
| `Scope` | `PerChannel` | `PerRecipient` or `PerChannel`. |
| `Order` | `null` | Lower executes earlier. `null` runs after ordered items and preserves registration order. |
| `Predicate` | `null` | If provided and returns false, the resolver is skipped. |
| `ContinueOnResolvedModel` | `true` | When false, the chain stops after this resolver returns a model. |

---

## Writing a resolver

```csharp
public sealed class AddTenantBrandingResolver : IModelResolver
{
    public Task<IContentModel?> ResolveAsync(
        IDispatchCommunicationContext context,
        IContentModel currentModel,
        CancellationToken cancellationToken = default)
    {
        if (currentModel.Model is IDictionary<string, object?> bag)
        {
            bag["branding"] = new
            {
                tenant = context.PipelineIntent,
                logo = "https://cdn.example.com/logo.png"
            };
        }

        return Task.FromResult<IContentModel?>(currentModel);
    }
}
```

---

## Replace the model

```csharp
public sealed class ReplaceModelResolver : IModelResolver
{
    public Task<IContentModel?> ResolveAsync(
        IDispatchCommunicationContext context,
        IContentModel currentModel,
        CancellationToken cancellationToken = default)
    {
        var newModel = new ContentModel(
            TransactionModel.Create(new { Marker = "replaced" }),
            context.PlatformIdentities);

        return Task.FromResult<IContentModel?>(newModel);
    }
}
```

---

## Scope guidance

**PerRecipient** is best for:
- Pulling user profile data.
- Shared, recipient-level enrichment.

**PerChannel** is best for:
- Channel-specific data or formatting.
- Conditional changes based on `ChannelId` or `ChannelProviderId`.

Notes:
- PerRecipient runs **before** channel selection, so `ChannelId` is null.
- PerChannel runs **after** channel selection, right before communication rendering.

---

## Performance tips

- Keep resolvers fast and avoid blocking I/O.
- Use predicates to avoid unnecessary work.
- When possible, use PerRecipient for shared data and keep PerChannel light.

---

## Behavior summary

- Resolvers are optional; nothing runs unless registered.
- Order is deterministic.
- Returning `null` keeps the current model.
- `ContinueOnResolvedModel = false` stops the chain after a resolver returns a model.

