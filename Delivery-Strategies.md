# Delivery Strategies

Delivery strategies control how a pipeline chooses channel/provider pairs and when dispatching should stop.

Out of the box, Transmitly includes:
- `FirstMatch` (default): stop after the first successful dispatch result.
- `AnyMatch`: attempt all eligible channel/provider combinations until completion or failure.

Pipeline strategy is configured per pipeline via `UseFirstMatchPipelineDeliveryStrategy()`, `UseAnyMatchPipelineDeliveryStrategy()`, or `UsePipelineDeliveryStrategy(...)`.

## Delivery Strategies

`AnyMatch` ([code](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Configuration/Pipeline/Delivery/AnyMatchPipelineDeliveryStrategy.cs)):
- Loops through all eligible channel/provider combinations.
- Adds all returned results.
- Stops early when a failure status is encountered.

`FirstMatch` ([code](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Configuration/Pipeline/Delivery/FirstMatchPipelineDeliveryStrategy.cs)):
- Tries eligible channel/provider combinations in order.
- Returns as soon as a non-failure result set is produced.
- Continues only when a provider result is entirely failure statuses.

Note: strategies receive channel/provider groupings that were already filtered by pipeline restrictions, dispatch preferences, and identity address compatibility.

## Example

Use `AnyMatch` for fan-out behavior:

```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddPipeline("FirstPipeline", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress(), email =>
        {
            email.Subject.AddStringTemplate("Hey {{firstName}}, check out Transmitly");
            email.HtmlBody.AddStringTemplate("<strong>{{firstName}}</strong>, welcome!");
            email.TextBody.AddStringTemplate("{{firstName}}, welcome!");
        });

        pipeline.AddSms("+15551230000".AsIdentityAddress(), sms =>
        {
            sms.Message.AddStringTemplate("Check out Transmitly!");
        });

        pipeline.UseAnyMatchPipelineDeliveryStrategy();
    });
});
```

## Custom Delivery Strategy

To implement your own strategy:
- Inherit `BasePipelineDeliveryStrategyProvider`.
- Override `DispatchAsync(...)`.
- Register it per pipeline with `UsePipelineDeliveryStrategy(...)`.
- Optionally add an extension method for discoverability.

### Any Match Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Any Match Strategy
    participant Channel
    participant Channel Provider

    Client->>Any Match Strategy: Dispatch Communication
    loop for each pair in Channel, Channel Provider Groups
        Any Match Strategy->>Channel: Get Channel from group
        loop for each channel provider in Channel provider clients
            Any Match Strategy->>Channel Provider: Dispatch Communication
            Channel Provider-->>Any Match Strategy: store result(s)
            alt result is null or empty
                Any Match Strategy->>Any Match Strategy: Continue to next channel provider
            else result is not null or empty
                Any Match Strategy->>Any Match Strategy: Add result to result collection
                alt result contains a failure
                    Any Match Strategy-->>Client: Return failed result
                    Note over Client: Exit from Dispatch Communication
                else
                    Any Match Strategy->>Any Match Strategy: Continue to next channel provider group
                end
            end
        end
    end
    Any Match Strategy-->>Client: Return dispatch results
```
