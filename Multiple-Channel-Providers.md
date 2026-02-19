# Multiple Channel Providers
## Restricting by Channel Provider

You can restrict a configured channel to one or more provider ids with `AddChannelProviderFilter(...)`.

In this example, the `Welcome` pipeline email channel is restricted to `smtpServer` only.
`OtherPipeline` has no channel-provider restriction, so Transmitly will consider all registered providers for that channel in registration order.

```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddSmtpSupport(smtp =>
    {
        smtp.Host = "smtp.domain.com";
        smtp.UserName = "serverUsername";
        smtp.Password = "serverPassword";
    }, "smtpServer")
    .AddInfobipSupport(infobip =>
    {
        infobip.ApiKey = "apiKey";
    }, "defaultInfobip")
    .AddPipeline("Welcome", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress("The Transmitly group"), email =>
        {
            email.Subject.AddStringTemplate("Welcome");
            email.TextBody.AddStringTemplate("Thanks for signing up.");

            // Restrict this channel to one provider id.
            email.AddChannelProviderFilter("smtpServer");
        });
    })
    .AddPipeline("OtherPipeline", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress("The Transmitly group"), email =>
        {
            email.Subject.AddStringTemplate("General update");
            email.TextBody.AddStringTemplate("This can use any eligible provider.");
        });
    });
});
```

## Fallback Example

A common setup is a primary and secondary SMTP provider.
With the default `FirstMatch` strategy:
- If no provider filter is configured, provider selection follows registration order.
- If the first provider fails, dispatch attempts continue to the next eligible provider.

```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddSmtpSupport(smtp =>
    {
        smtp.Host = "smtp.primary.domain.com";
        smtp.UserName = "primaryUser";
        smtp.Password = "primaryPassword";
    }, "primarySmtp")
    .AddSmtpSupport(smtp =>
    {
        smtp.Host = "smtp.secondary.domain.com";
        smtp.UserName = "secondaryUser";
        smtp.Password = "secondaryPassword";
    }, "secondarySmtp")
    .AddPipeline("Welcome", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress("The Transmitly group"), email =>
        {
            email.Subject.AddStringTemplate("Welcome");
            email.TextBody.AddStringTemplate("Fallback is enabled because no provider filter is set.");
        });
    })
    .AddPipeline("ClassifiedReport", pipeline =>
    {
        pipeline.AddEmail("secure@my.app".AsIdentityAddress("The Transmitly group"), email =>
        {
            email.Subject.AddStringTemplate("Classified report");
            email.TextBody.AddStringTemplate("This must use the secure SMTP provider.");
            email.AddChannelProviderFilter("secondarySmtp");
        });
    });
});
```

*Note: examples use the Microsoft DI integration package `Transmitly.Microsoft.Extensions.DependencyInjection`.*
