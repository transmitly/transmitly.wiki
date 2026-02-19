# Platform Identity Profile Enrichers

`PlatformIdentityProfile` enrichers are a pre-dispatch extension point for mutating recipient identity data before Transmitly creates recipient contexts and dispatches channel messages.

Use them to:
- Normalize or repair incoming identity data.
- Add or replace identity addresses before channel routing.
- Stamp metadata on concrete profile types used by personas/templates.

## When Enrichers Run

During `DispatchAsync(...)`, enrichers run after platform identity resolution (when dispatching by `IPlatformIdentityReference`) and before dispatch coordination.

Resolver/enricher ordering:
- Dispatch by `IPlatformIdentityReference`: `Resolver -> Profile Enrichers -> Dispatch`.
- Dispatch by `IPlatformIdentityProfile`: `Profile Enrichers -> Dispatch` (resolver step is skipped).

High-level flow:
1. Resolve identity references into `IPlatformIdentityProfile` instances (if references were provided).
2. Run registered `IPlatformIdentityProfileEnricher` implementations.
3. Build recipient contexts and continue pipeline/channel dispatch.

This means all downstream dispatch stages operate on the enriched profile state.

## Workflow

```text
DispatchAsync(...)
  |
  +-- If input is IdentityReference[]
  |      -> Resolve via IPlatformIdentityResolver
  |      -> Produce IPlatformIdentityProfile[]
  |
  +-- Run IPlatformIdentityProfileEnricher(s)
  |      -> Apply type filter
  |      -> Order by Order (ascending)
  |      -> Mutate profile(s)
  |
  +-- Create recipient contexts
  |
  +-- Execute pipeline delivery strategy
  |
  +-- Dispatch to channel provider(s)
```

## Enricher Contract

Implement `IPlatformIdentityProfileEnricher`:

```csharp
using System.Linq;
using Transmitly;
using Transmitly.PlatformIdentity.Configuration;

public sealed class NormalizeAddressProfileEnricher : IPlatformIdentityProfileEnricher
{
    public Task EnrichIdentityProfileAsync(IPlatformIdentityProfile identityProfile)
    {
        if (identityProfile is PlatformIdentityProfile profile)
        {
            profile.Addresses = profile.Addresses
                .Select(a => new PlatformIdentityAddress(a.Value.Trim().ToLowerInvariant()))
                .Cast<IPlatformIdentityAddress>()
                .ToArray();
        }

        return Task.CompletedTask;
    }
}
```

Register it on `CommunicationsClientBuilder`:

```csharp
var client = new CommunicationsClientBuilder()
    .AddPlatformIdentityProfileEnricher<NormalizeAddressProfileEnricher>()
    .BuildClient();
```

## Type Filtering and Order

Each enricher registration supports:
- `platformIdentityType`: optional filter; only runs for matching profile `Type`.
- `order`: deterministic ascending execution order (`lower` runs first).

Example:

```csharp
var client = new CommunicationsClientBuilder()
    .AddPlatformIdentityProfileEnricher<DefaultEnricher>()
    .AddPlatformIdentityProfileEnricher<MemberAuditEnricher>("member", order: 10)
    .AddPlatformIdentityProfileEnricher<MemberAddressEnricher>("member", order: 20)
    .BuildClient();
```

Behavior details:
- Type match is case-insensitive.
- Enrichers with `null`/empty `platformIdentityType` run for all profiles.
- If a profile `Type` is `null`/empty, only global (`null`/empty type) enrichers run.
- Enrichers execute sequentially for each profile.

## Failure Behavior

If any enricher throws (or cannot be instantiated), dispatch short-circuits and returns `PlatformIdentityProfileEnrichmentFailed`.

Implications:
- Channel dispatch does not proceed for that operation.
- Keep enrichers deterministic and fail-fast; handle expected recoverable cases internally.

## Interaction with Identity Resolvers

Enrichers apply to both dispatch entry modes:
- Dispatch with explicit `IPlatformIdentityProfile` collection.
- Dispatch with `IPlatformIdentityReference` collection (after resolver output is produced).

This allows resolver output to be post-processed consistently without changing resolver logic.

## Example: Enrich a Member Profile from Another Service

A common DDD flow is:
1. A resolver returns a lightweight `member` profile (id/type/base addresses).
2. An enricher calls a member service to hydrate that profile with domain-specific details.

This assumes resolver output has already been produced; the enricher is the next stage in the workflow.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Transmitly;
using Transmitly.PlatformIdentity.Configuration;

public interface IMemberDetailsService
{
    Task<MemberDetails?> GetByMemberIdAsync(string memberId);
}

public sealed record MemberDetails(
    string? PreferredEmail,
    string? PreferredSms,
    string? LoyaltyTier,
    string? Locale);

public sealed class MemberProfile : IPlatformIdentityProfile
{
    public string? Id { get; set; }
    public string? Type { get; set; } = "member";
    public IReadOnlyCollection<IPlatformIdentityAddress> Addresses { get; set; } = Array.Empty<IPlatformIdentityAddress>();

    // Domain fields used by personas/templates/content enrichers.
    public IDictionary<string, string?> Attributes { get; } =
        new Dictionary<string, string?>(StringComparer.OrdinalIgnoreCase);
}

public sealed class MemberDetailsEnricher(IMemberDetailsService memberDetailsService) : IPlatformIdentityProfileEnricher
{
    private readonly IMemberDetailsService _memberDetailsService = memberDetailsService;

    public async Task EnrichIdentityProfileAsync(IPlatformIdentityProfile identityProfile)
    {
        if (identityProfile is not MemberProfile profile || string.IsNullOrWhiteSpace(profile.Id))
            return;

        var details = await _memberDetailsService.GetByMemberIdAsync(profile.Id).ConfigureAwait(false);
        if (details is null)
            return;

        profile.Attributes["loyaltyTier"] = details.LoyaltyTier;
        profile.Attributes["locale"] = details.Locale;

        var addresses = profile.Addresses.ToList();

        if (!string.IsNullOrWhiteSpace(details.PreferredEmail) &&
            addresses.All(a => !string.Equals(a.Value, details.PreferredEmail, StringComparison.OrdinalIgnoreCase)))
        {
            addresses.Add(new PlatformIdentityAddress(details.PreferredEmail));
        }

        if (!string.IsNullOrWhiteSpace(details.PreferredSms) &&
            addresses.All(a => !string.Equals(a.Value, details.PreferredSms, StringComparison.OrdinalIgnoreCase)))
        {
            addresses.Add(new PlatformIdentityAddress(details.PreferredSms));
        }

        profile.Addresses = addresses;
    }
}
```

Registration with Microsoft DI integration:

```csharp
builder.Services.AddScoped<IMemberDetailsService, MemberDetailsApiClient>();

builder.Services.AddTransmitly(tly =>
{
    tly.AddPlatformIdentityProfileEnricher<MemberDetailsEnricher>("member", order: 50);
});
```

## Construction and DI Considerations

By default, Transmitly creates enricher instances via `Activator.CreateInstance(...)` from registration type metadata.

Practical guidance:
- Provide a public parameterless constructor for enricher classes when using default client middleware.
- If you need constructor-injected dependencies, use `Transmitly.Microsoft.Extensions.DependencyInjection` so enrichers can be created through `IServiceCollection` registration.
- If you are not using that package, provide custom client middleware/factory for enricher creation.

## Recommended Practices

- Keep enrichers focused: one concern per enricher.
- Use `order` to make cross-enricher dependencies explicit.
- Network-bound/service calls are a valid and common enricher pattern (especially in DDD) when building a complete profile from multiple bounded contexts.
- For network-bound enrichers, define clear timeout/retry policies and keep an explicit latency budget so dispatch remains predictable.
- Make transformations idempotent to keep retries safe.
- Prefer type-filtered enrichers when behavior is domain-specific.

## Related APIs

- `IPlatformIdentityProfileEnricher`
- `CommunicationsClientBuilder.AddPlatformIdentityProfileEnricher<TEnricher>(string? platformIdentityType = null, int order = 0)`
- `PlatformIdentityProfileEnricherConfigurationBuilder.Add<TEnricher>(string? platformIdentityType = null, int order = 0)`
