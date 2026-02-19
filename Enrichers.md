# Enrichers
## Overview

Enrichers are pipeline extension points that shape data before message content is rendered and dispatched.

Current enricher concepts:
- `PlatformIdentityProfile` enrichers: mutate or hydrate recipient identity profiles before recipient context creation and dispatch.
- `ContentModel` enrichers: mutate or replace the content model used by templates/channels during dispatch.

## Enricher Workflow

```text
DispatchAsync(...)
  |
  +-- (optional) Resolve identity references -> IPlatformIdentityProfile[]
  |
  +-- Run PlatformIdentityProfile enrichers
  |
  +-- Build dispatch/content context
  |
  +-- Run ContentModel enrichers (by scope/order)
  |
  +-- Render templates and dispatch channels/providers
```

## Enricher Docs

- [Platform Identity Profile Enrichers](./Platform-Identity-Profile-Enrichers)
- [ContentModel Enrichers](./Content-Model-Enrichers)
