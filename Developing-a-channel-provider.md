Creating a very simple channel provider that will write info to the debugger console.

## Create a new class library project

```bash
mkdir transmitly-channel-provider-debugger
cd transmitly-channel-provider-debugger
dotnet new classlib
```

## Add dependencies
Add the Transmitly package from nuget

```bash
dotnet add package Transmitly
```

## Channel provider dispatcher
The channel provider dispatcher takes care of dispatching. For this example, we're going to listen to all channels and write to the debugger console. 

```csharp
sealed class DebuggerChannelProviderDispatcher : IChannelProviderDispatcher<object>
{
    public Task<IReadOnlyCollection<IDispatchResult?>> DispatchAsync(object communication, IDispatchCommunicationContext communicationContext, CancellationToken cancellationToken)
    {
        System.Diagnostics.Debug.WriteLine("Dispatch communication for Pipeline '{0}' for channel '{1}'", communicationContext.PipelineName, communicationContext.ChannelId);
        return Task.FromResult<IReadOnlyCollection<IDispatchResult?>>([new DispatchResult(DispatchStatus.Delivered)]);
    }
}
```

## Configuration extensions
Create your extension. In order to make all channel providers easily discoverable, we use extension methods in the Transmitly namespace to register all channel providers.

The simplest approach is to create two extension methods:
 * `Debugger(this ChannelProviders channelProviders, string? providerId = null)`
   * Adds an extension to the `ChannelProviders` object. The channel providers object allows clients to reference your channel provider id in a strongly typed and discoverable way.
 * `AddDebuggerSupport(this CommunicationsClientBuilder builder, Action<DebuggerOptions> options, string? providerId = null)`
   * Wires up the channel provider dispatcher.
   * In this case, we are wiring a channel provider dispatcher that will take in an `object` and will listen to `any` channel. [More advanced channel providers](https://github.com/transmitly/transmitly-channel-provider-twilio/blob/main/src/Transmitly.ChannelProvider.Twilio/TwilioChannelProviderExtensions.cs) may have a channel provider dispatcher per channel, delivery results or any number of other features. 

```csharp
namespace Transmitly;
public static class DebuggerChannelProviderExtension
{
    private const string ChannelId = "Debugger";
    
    /// <summary>
    /// Gets the channel provider id for Debugger Channel provider.
    /// </summary>
    /// <param name="channelProviders">Channel providers object.</param>
    /// <param name="providerId">Optional channel provider Id.</param>
    /// <returns>Debugger channel provider id.</returns>
    public static string Debugger(this ChannelProviders channelProviders, string? providerId = null)
    {
        Guard.AgainstNull(channelProviders);
        return channelProviders.GetId(ChannelId, providerId);
    }

    /// <summary>
    /// Adds channel provider support for Debugger
    /// </summary>
    /// <param name="builder">Communications builder.</param>
    /// <param name="options">Twilio options.</param>
    /// <param name="providerId">Optional channel provider Id.</param>
    /// <returns></returns>
    public static CommunicationsClientBuilder AddDebuggerSupport(this CommunicationsClientBuilder builder, string? providerId = null)
    {
        builder.ChannelProvider
            .Build(Id.ChannelProvider.Debugger(providerId))
            .AddDispatcher<DebuggerChannelProviderDispatcher, object>()
            .Register();

        return builder;
    } 
}
```




## Using the channel provider

```csharp
ICommunicationsClient communicationsClient = new CommunicationsClientBuilder()
.AddDebuggerSupport()
.AddPipeline("WelcomeKit", pipeline =>
{
    pipeline.AddEmail("welcome@my.app".AsIdentityAddress("Welcome Committee"), email =>
    {
       email.Subject.AddStringTemplate("Thanks for creating an account!");
       email.HtmlBody.AddStringTemplate("Check out the <a href=\"https://my.app/getting-started\">Getting Started</a> section to see all the cool things you can do!");
       email.TextBody.AddStringTemplate("Check out the Getting Started (https://my.app/getting-started) section to see all the cool things you can do!");
    });
.BuildClient();

```

## Full sample

```csharp
using Transmitly.ChannelProvider;

namespace Transmitly;

public static class DebuggerChannelProviderExtension
{
    private const string ChannelId = "Debugger";
    /// <summary>
    /// Gets the channel provider id for Debugger.
    /// </summary>
    /// <param name="channelProviders">Channel providers object.</param>
    /// <param name="providerId">Optional channel provider Id.</param>
    /// <returns>Debugger channel provider id.</returns>
    public static string Debugger(this ChannelProviders channelProviders, string? providerId = null)
    {
        Guard.AgainstNull(channelProviders);
        return channelProviders.GetId(ChannelId, providerId);
    }

    /// <summary>
    /// Adds channel provider support for Debugger
    /// </summary>
    /// <param name="builder">Communications builder.</param>
    /// <param name="providerId">Optional channel provider Id.</param>
    /// <returns></returns>
    public static CommunicationsClientBuilder AddDebuggerSupport(this CommunicationsClientBuilder builder, string? providerId = null)
    {
        builder.ChannelProvider
            .Build(Id.ChannelProvider.Debugger(providerId))
            .AddDispatcher<DebuggerChannelProviderDispatcher, object>()
            .Register();

        return builder;
    }  
}

sealed class DebuggerChannelProviderDispatcher : IChannelProviderDispatcher<object>
{
    public Task<IReadOnlyCollection<IDispatchResult?>> DispatchAsync(object communication, IDispatchCommunicationContext communicationContext, CancellationToken cancellationToken)
    {
        System.Diagnostics.Debug.WriteLine("Dispatch communication for Pipeline '{0}' for channel '{1}'", communicationContext.PipelineName, communicationContext.ChannelId);
        return Task.FromResult<IReadOnlyCollection<IDispatchResult?>>([new DispatchResult(DispatchStatus.Delivered)]);
    }
}
```

### Example output

```
Dispatch communication for Pipeline 'WelcomeKit' for channel 'Email'
```

[Check out the very similar logging channel provider in samples](https://github.com/transmitly/transmitly/tree/main/samples/Transmitly.ChannelProvider.Logger). Looking for something more advanced? [Check out the other channel providers.](https://github.com/transmitly/transmitly?tab=readme-ov-file#supported-channel-providers)