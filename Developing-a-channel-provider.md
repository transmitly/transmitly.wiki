# Developing a Channel Provider
Creating a very simple channel provider that writes dispatch details to the debugger output.

## Create a New Class Library Project

```bash
mkdir transmitly-channel-provider-debugger
cd transmitly-channel-provider-debugger
dotnet new classlib
```

## Add Dependencies

```bash
dotnet add package Transmitly
```

## Channel Provider Dispatcher

For this example, the dispatcher accepts `object` and supports any channel id you register.

```csharp
using Transmitly.ChannelProvider;

sealed class DebuggerChannelProviderDispatcher : IChannelProviderDispatcher<object>
{
    public Task<IReadOnlyCollection<IDispatchResult?>> DispatchAsync(
        object communication,
        IDispatchCommunicationContext communicationContext,
        CancellationToken cancellationToken)
    {
        System.Diagnostics.Debug.WriteLine(
            "Dispatch communication for Pipeline '{0}' on channel '{1}'",
            communicationContext.PipelineIntent,
            communicationContext.ChannelId);

        IReadOnlyCollection<IDispatchResult?> results =
        [
            new DispatchResult(CommunicationsStatus.Success("DebuggerChannelProvider", "Debugger dispatch complete"))
        ];

        return Task.FromResult(results);
    }
}
```

## Configuration Extensions

Expose an id helper and a registration helper in the `Transmitly` namespace.

```csharp
using Transmitly.ChannelProvider;

namespace Transmitly;

public static class DebuggerChannelProviderExtension
{
    private const string ProviderRootId = "Debugger";

    public static string Debugger(this ChannelProviders channelProviders, string? providerId = null)
    {
        Guard.AgainstNull(channelProviders);
        return channelProviders.GetId(ProviderRootId, providerId);
    }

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

## Using the Channel Provider

```csharp
ICommunicationsClient communicationsClient = new CommunicationsClientBuilder()
    .AddDebuggerSupport()
    .AddPipeline("WelcomeKit", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress("Welcome Committee"), email =>
        {
            email.Subject.AddStringTemplate("Thanks for creating an account!");
            email.HtmlBody.AddStringTemplate("Check out the Getting Started page.");
            email.TextBody.AddStringTemplate("Check out the Getting Started page.");
        });
    })
    .BuildClient();
```

### Example Output

```text
Dispatch communication for Pipeline 'WelcomeKit' on channel 'Email'
```

[See a similar sample provider](https://github.com/transmitly/transmitly/tree/main/samples/Transmitly.ChannelProvider.Logger).
