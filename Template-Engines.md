# Template Engines
Templating lets you define message formats with placeholders and render them with runtime data.

Transmitly ships with a no-op template engine by default. To render placeholders like `{{name}}`, add a template-engine package such as:
- [Transmitly.TemplateEngine.Scriban](https://github.com/transmitly/transmitly-template-engine-scriban)
- [Transmitly.TemplateEngine.Fluid](https://github.com/transmitly/transmitly-template-engine-fluid)

## Example

```csharp
using Transmitly;

ICommunicationsClient communicationsClient = new CommunicationsClientBuilder()
    .AddSmtpSupport(options =>
    {
        options.Host = "smtp.example.com";
        options.Port = 587;
        options.UseSsl = true;
        options.UserName = "MySmtpUsername";
        options.Password = "MyPassword";
    })
    .AddScribanTemplateEngine()
    .AddPipeline("WelcomeKit", pipeline =>
    {
        pipeline.AddEmail("welcome@my.app".AsIdentityAddress("Welcome Committee"), email =>
        {
            email.Subject.AddStringTemplate("Thanks for creating an account, {{name}}!");
            email.HtmlBody.AddStringTemplate("{{name}}, check out Getting Started.");
            email.TextBody.AddStringTemplate("{{name}}, check out Getting Started.");
        });
    })
    .BuildClient();
```

## Install Scriban Support
Install Scriban support:

```bash
dotnet add package Transmitly.TemplateEngine.Scriban
```

Note: only a single configured template engine is active at runtime.

## Dispatch with a Transactional Model
Dispatch with a transactional model so template variables can be resolved:

```csharp
var result = await communicationsClient.DispatchAsync(
    "WelcomeKit",
    "newAccount@gmail.com",
    new
    {
        name = newAccount.FullName
    });
```

If no template engine is configured, template content is passed through as-is.
