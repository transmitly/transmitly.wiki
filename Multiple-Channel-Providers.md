# Description
In this example, we've restrict our "Welcome" email to use our legacy SMTP server only. We accomplish this by giving the AddMailKitSupport configuration a unique id, "smtpServer". Additionally, in the "Welcome" pipeline email, we specify the "allowed channels". In this case, we only want to the "smtpServer". 

The "OtherPipeline", we are not specifying a list of allowed channel providers. In this case, Transmitly will use the channel providers that support the channel in the order it was registered. In this case, the "smtpServer" will be used. In the event of an error, the communication would then attempt to send out through Infobip.


## Restricting by Channel
In the case of specifying the allowed channel providers we would not fallback to a different provider.


```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddMailKitSupport(mailkit =>
    {
        mailkit.Host = "smtp.domain.com";
        mailkit.UserName = "serverUsername";
        mailkit.Password = "serverPassword";
    },"smtpServer")
    .AddInfobipSupport(infobip =>
    {
        infobip.ApiKey = "apiKey";
    }, "defaultInfobip")
    .AddPipeline("Welcome", pipeline =>
    {
        //We've restricted this communication to the "smtpServer" only.
        //If it fails, it will not fallback to another channel provider.
        pipeline.AddEmail(tlyConfig.DefaultEmailFromAddress.AsIdentityAddress("The Transmit.ly group"), email =>
        {
            email.Subject.AddStringTemplate("Hey, Check out Transmit.ly! " + Emoji.Robot);
            email.HtmlBody.AddStringTemplate("Hey <strong>{{firstName}}</strong>, check out <a href=\"https://transmit.ly\" title=\"Transmit.ly\">this cool new library</a> for managing transactional communications in your app.");
            email.TextBody.AddStringTemplate("Hey, check out this cool new library. https://transmitly.ly");
        }, "smtpServer");
    })
    .AddPipeline("OtherPipeline", pipeline =>
    {
        //Without the "allowed channel providers" list, we are allowing any registered channel provider that supports this channel.
        //In this case, it will attempt SMTP; if it fails; Infobip.
        pipeline.AddEmail(tlyConfig.DefaultEmailFromAddress.AsIdentityAddress("The Transmit.ly group"), email =>
        {
            email.Subject.AddStringTemplate("Hey Check out secure Transmit.ly " + Emoji.Robot);
            email.HtmlBody.AddStringTemplate("Hey <strong>{{firstName}}</strong>, check out <a href=\"https://secure.transmit.ly\" title=\"Transmit.ly\">this cool new library</a> for managing transactional communications in your app.");
            email.TextBody.AddStringTemplate("Hey, check out this cool new library. https://secure.transmitly.ly");
        });
    });
});
```
## Fallback

One common example is having two SMTP servers. For example, a primary and secondary smtp server.

Additionally, you may have a need to send certain pipeline communications using a general vs secure channel provider. In this example we are specifying a general SMTP server (smtp.domain.com) and a secure SMTP server (secure.smtp.domain.com). We are also restricting our pipelines to only use a specific SMTP server or channel provider.
```csharp
builder.Services.AddTransmitly(tly =>
{
    tly.AddMailKitSupport(mailkit =>
    {
        mailkit.Host = "smtp.domain.com";
        mailkit.UserName = "serverUsername";
        mailkit.Password = "serverPassword";
    }, "generalSMTP") //notice our channel provider can now be referenced by this Id
    .AddMailKitSupport(mailkit =>
    {
        mailkit.Host = "secure.smtp.domain.com";
        mailkit.UserName = "serverUsername";
        mailkit.Password = "serverPassword";
    }, "secureSMTP")
    .AddPipeline("Welcome", pipeline =>
    {
        //this communication will only use the "generalSMTP" server
        pipeline.AddEmail(tlyConfig.DefaultEmailFromAddress.AsIdentityAddress("The Transmit.ly group"), email =>
        {
            email.Subject.AddStringTemplate("Hey, Check out Transmit.ly! " + Emoji.Robot);
            email.HtmlBody.AddStringTemplate("Hey <strong>{{firstName}}</strong>, check out <a href=\"https://transmit.ly\" title=\"Transmit.ly\">this cool new library</a> for managing transactional communications in your app.");
            email.TextBody.AddStringTemplate("Hey, check out this cool new library. https://transmitly.ly");
        }, "generalSMTP");
    })
    //this communication will only use the "secureSMTP" server
    .AddPipeline("ClassifiedReport", pipeline =>
    {
        pipeline.AddEmail(tlyConfig.DefaultEmailFromAddress.AsIdentityAddress("The Transmit.ly group"), email =>
        {
            email.Subject.AddStringTemplate("Hey Check out secure Transmit.ly " + Emoji.Robot);
            email.HtmlBody.AddStringTemplate("Hey <strong>{{firstName}}</strong>, check out <a href=\"https://secure.transmit.ly\" title=\"Transmit.ly\">this cool new library</a> for managing transactional communications in your app.");
            email.TextBody.AddStringTemplate("Hey, check out this cool new library. https://secure.transmitly.ly");
        }, "secureSMTP");
    });
});

```

*Note examples are utilizing the [Microsoft DI extensions](https://github.com/dotnet/runtime/tree/main/src/libraries/Microsoft.Extensions.DependencyInjection)