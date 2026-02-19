# Delivery Reports
Delivery reports capture communication lifecycle events after dispatch starts. They are useful for logging, auditing, retry workflows, analytics, and webhooks.

## Example

Register a handler with `AddDeliveryReportHandler`:

```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddDeliveryReportHandler(report =>
    {
        logger.LogInformation(
            "[{channelId}:{channelProviderId}:{eventName}] Id={id}; Status={status}({code})",
            report.ChannelId,
            report.ChannelProviderId,
            report.EventName,
            report.ResourceId,
            report.Status.Type,
            report.Status.Code);

        return Task.CompletedTask;
    });
});
```

## Events

Built-in event names are available through `DeliveryReport.Event`:
- `DeliveryReport.Event.Delivered()`
- `DeliveryReport.Event.Error()`
- `DeliveryReport.Event.Dispatched()`
- `DeliveryReport.Event.Dispatch()`
- `DeliveryReport.Event.StatusChanged()`

Third-party channel provider packages can add additional event names.

## Filters

`AddDeliveryReportHandler` supports optional filters:
- Event names: only handle selected events.
- Channel ids: only handle selected channels.
- Channel provider ids: only handle selected providers.
- Pipeline intents: only handle selected pipeline intents.

Example:

```csharp
tly.AddDeliveryReportHandler(
    report =>
    {
        logger.LogInformation("Dispatched Id={id}", report.ResourceId);
        return Task.CompletedTask;
    },
    filterEventNames: [DeliveryReport.Event.Dispatched()],
    filterChannelIds: [Id.Channel.Email()],
    filterPipelineIntents: ["WelcomeKit"]);
```

## Channel Provider Webhooks

Some providers send asynchronous status callbacks (for example, Twilio webhooks). Use the MVC integration packages to bind provider callbacks and forward them into delivery reports:
- `Transmitly.Microsoft.AspnetCore.Mvc`
- `Transmitly.Microsoft.Aspnet.Mvc`
