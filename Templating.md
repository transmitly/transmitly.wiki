Templating is a very common approach when you want to define a set format around a common message. You've probably noticed a few places you want or already use templated communications. You may have also noticed that out of the box, Transmitly does not do any templating. Don't fret! 

Like everything else with Transmitly you're in control of the dependencies and features you pull into your project. Templating is no different.

Today Transmitly supports two very popular template engines that work by using mustache formatting (ex. `{{ variable }}` ): [Scribian](https://github.com/transmitly/transmitly-template-engine-scriban) & [Fluid](https://github.com/transmitly/transmitly-template-engine-fluid)


As an example, we'll add templating to the email we setup in the [quick start](https://github.com/transmitly/transmitly#quick-start)

## Example

```csharp
using Transmitly;

ICommunicationsClient communicationsClient = new CommunicationsClientBuilder()
.AddMailKitSupport(options =>
{
  options.Host = "smtp.example.com";
  options.Port = 587;
  options.UseSsl = true;
  options.UserName = "MySMTPUsername";
  options.Password = "MyPassword";
})
.AddPipeline("WelcomeKit", pipeline =>
{
    pipeline.AddEmail("welcome@my.app".AsIdentityAddress("Welcome Committee"), email =>
    {
       email.Subject.AddStringTemplate("Thanks for creating an account!");
       email.HtmlBody.AddStringTemplate("{{name}}, check out the <a href=\"https://my.app/getting-started\">Getting Started</a> section to see all the cool things you can do!");
       email.TextBody.AddStringTemplate("{{name}} check out the Getting Started (https://my.app/getting-started) section to see all the cool things you can do!");
    });
.BuildClient();

builder.Services.AddSingleton(communicationsClient);
```

Notice we've added the `{{name}}` variable to our email template. If we run it without a template engine, you'll see the same content we've got here. Not very helpful. Let's add Scribian!

```bash
dotnet add package Transmitly.TemplateEngine.Scriban
```

Next, we'll add `AddScribanTemplateEngine();` to our configuration to use the template Scriban engine. 

Note: _Only a single configured template engine is supported at a time_.

```csharp
using Transmitly;

ICommunicationsClient communicationsClient = new CommunicationsClientBuilder()
.AddMailKitSupport(options =>
{
  options.Host = "smtp.example.com";
  options.Port = 587;
  options.UseSsl = true;
  options.UserName = "MySMTPUsername";
  options.Password = "MyPassword";
})
.AddScribanTemplateEngine();
.AddPipeline("WelcomeKit", pipeline =>
{
    pipeline.AddEmail("welcome@my.app".AsIdentityAddress("Welcome Committee"), email =>
    {
       email.Subject.AddStringTemplate("Thanks for creating an account!");
       email.HtmlBody.AddStringTemplate("{{name}}, check out the <a href=\"https://my.app/getting-started\">Getting Started</a> section to see all the cool things you can do!");
       email.TextBody.AddStringTemplate("{{name}} check out the Getting Started (https://my.app/getting-started) section to see all the cool things you can do!");
    });
.BuildClient();

builder.Services.AddSingleton(communicationsClient);
```

Again pulling from our quick start, we need to use a transactional model to give the template engine context of what to replace `{{name}}` with. For this we'll update that empty anonymous type to pass in the name from our CreateAccount result.

```csharp
class AccountRegistrationService
{
  private readonly ICommunicationsClient _communicationsClient;
  public AccountRegistrationService(ICommunicationsClient communicationsClient)
  {
    _communicationsClient = communicationsClient;
  }

  public async Task<Account> RegisterNewAccount(AccountVM account)
  {
    //Validate and create the Account
    var newAccount = CreateAccount(account);

    //Dispatch (Send) our configured email
    var result = await _communicationsClient.DispatchAsync("WelcomeKit", "newAccount@gmail.com", new 
    {
        name = newAccount.FullName
    });

    if(result.IsSuccessful)
      return newAccount;

    throw Exception("Error sending communication!");
  }
}
```

That's it! This is just a very simple example of templating. You have the full power and functionality of the template engine you choose to use. So get to knocking out those templates!

