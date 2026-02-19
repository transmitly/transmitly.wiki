Model enrichers let you inspect the current dispatch context and mutate or replace the content model before a communication is rendered.

Only **content model enrichers** are supported.

DI integration is supported with `Transmitly.Microsoft.DependencyInjection`.

---

## How it works

Content model enrichers run in two scopes:
- **PerRecipient**: Runs once per recipient before channel selection.
- **PerChannel** (default): Runs for each channel dispatch and can use `ChannelId` and `ChannelProviderId`.

Enrichers run **in order** by:
1. `Order` ascending (lowest first).
2. Registration order for enrichers with the same order (or `Order = null`).

If an enricher returns **null**, the current model is preserved and the chain continues.
If an enricher returns a **model** and `ContinueOnEnrichedModel = false`, the chain stops.

---

## Registering enrichers

```csharp
var client = new CommunicationsClientBuilder()
    .AddContentModelEnricher<PerRecipientEnricher>(options =>
    {
        options.Scope = ContentModelEnricherScope.PerRecipient;
        options.Order = 20;
    })
    .AddContentModelEnricher<PerChannelEnricher>(options =>
    {
        options.Scope = ContentModelEnricherScope.PerChannel; // default
        options.Order = 30;
        options.Predicate = ctx => ctx.ChannelId == Id.Channel.Email();
    })
    .BuildClient();
```

### Content model registration options

| Option | Default | Notes |
|---|---|---|
| `Scope` | `PerChannel` | `PerRecipient` or `PerChannel`. |
| `Order` | `null` | Lower executes earlier. `null` runs after ordered items and preserves registration order. |
| `Predicate` | `null` | If provided and returns false, the enricher is skipped. |
| `ContinueOnEnrichedModel` | `true` | When false, the chain stops after this enricher returns a model. |

---

## Writing a content model enricher

```csharp
public sealed class AddRecipientBrandingEnricher : IContentModelEnricher
{
    public Task<IContentModel?> EnrichAsync(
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

## Reserved keys

The content model reserves these top-level keys:
- `trx`
- `pid`

Content model enrichers cannot modify, remove, or replace these keys.
Nested objects under `trx` and `pid` are read-only as well.

Attempts to mutate protected keys throw `InvalidOperationException`.

Enrichers should add their own keys (for example `branding`, `tenant`, `channelData`) instead.

---

## Replace the model

You can still return a replacement content model from an enricher. Protected keys (`trx` and `pid`) are preserved from the prior model.

```csharp
public sealed class ReplaceContentModelEnricher : IContentModelEnricher
{
    public Task<IContentModel?> EnrichAsync(
        IDispatchCommunicationContext context,
        IContentModel currentModel,
        CancellationToken cancellationToken = default)
    {
        var newModel = new ContentModel(
            TransactionModel.Create(new { Marker = "replaced", extra = "value" }),
            context.PlatformIdentities);

        return Task.FromResult<IContentModel?>(newModel);
    }
}
```

---

## Scope guidance

**PerRecipient content model** is best for:
- Pulling user profile data.
- Shared, recipient-level enrichment.

**PerChannel content model** is best for:
- Channel-specific data or formatting.
- Conditional changes based on `ChannelId` or `ChannelProviderId`.

Notes:
- PerRecipient runs **before** channel selection, so `ChannelId` is null.
- PerChannel runs **after** channel selection, right before communication rendering.

---

## Performance tips

- Keep enrichers fast and avoid blocking I/O.
- Use predicates to avoid unnecessary work.
- Keep per-channel enrichers focused on channel-specific concerns.

---

## Behavior summary

- Enrichers are optional; nothing runs unless registered.
- Order is deterministic.
- Returning `null` keeps the current model.
- `ContinueOnEnrichedModel = false` stops the chain after an enricher returns a model.