At first glance, the dispatch result returned by the Dispatch call doesn't give you a whole lot of information about the resulting communication(s). This is by design. Nearly all channels will have a varying amount of status prior to _actually_ dispatching your communication to the recipient. Instead of cluttering up your business logic, we've abstracted away this vital information into `Delivery Reports`. By offloading the channel statuses contents of your communications to a delivery report your business logic stays simple and focused on only knowing what to do if we couldn't get your communication to the intended service.

## Example

Delivery reports are handled by calling the `AddDeliveryReportHandler` to your Transmitly configuration

```csharp
builder.Services.AddTransmitly(tly =>
{
    AddTwilioSupport(tly, tlyConfig);
    .AddDeliveryReportHandler((report) =>
    {
        logger.LogInformation("[{channelId}:{channelProviderId}] Id={id}; Status={status}", 
            report.ChannelId, report.ChannelProviderId, report.ResourceId, report.DispatchStatus
        );
        return Task.CompletedTask;
    })
    //rest of your configuration
```

From our example above, we've added a simple delivery report handler that will log ALL events that are triggered from the channel provider. 

## Events:
* Delivered - The communication has been delivered to the recipient(s).
* Error - The channel provider encountered an error.
* Dispatched - The communication has been delivered/dispatched to the channel provider.
* Dispatch - The communication is in the processes of dispatching (pre-channel provider).
* StatusChanged - The status of the communication has changed.

* Note: 3rd party libraries can add their own events. You will always have a strongly typed way of accessing the event names by using the extensions on the [DeliveryReport.Event](https://github.com/transmitly/transmitly/blob/5c9b0bcdf92ef1eb5808eb0f29f2fc8901711803/src/Transmitly/DeliveryReportEventName.cs) property. For example: DeliveryReport.Event.Delivered()

## Filters
Delivery report handlers also support the ability to filter out by three method:
* Event Names - List of the the events to handle. Defaults to any event.
* Channel Ids - List of the channel ids to handle. Default to any channel.
* Channel Provider Ids - List of the channel provider ids to a handle. Defaults to any channel provider.
* Pipeline Name - List of pipeline names to handle. Defaults to any pipeline.


## Channel Provider Webhooks
Some channel providers like Twilio, will send status updates via a webhook. These channel provider specific webhooks are handled and redirected to a delivery report handler by using the [Transmitly.Microsoft.Aspnet.Mvc](https://github.com/transmitly/transmitly-microsoft-aspnet-mvc) library. 