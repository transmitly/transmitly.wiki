Perhaps one of the things you'll notice when getting started with Transimitly is when working with channel configuration you're always using a `Template` of some kind. Going back to the quick start example, take note of the `AddStringTemplate` method that is used for every part of the email parts. 

Using the `Add*Template` convention has a few advantages:
 * Makes the intent of how you're loading your templates clear and consistent.
 * Enables you to add culture aware templates by providing the optional culture for the template. Default is invariant culture.
 * Extensibility - Add your own extension methods to make it work for your application.

## Extensions
* `AddStringTemplate` - The simplistic configuration. You provide the string, Transmitly will use it.
* `AddEmbeddedResourceTemplate` - Provide the assembly resource location to load content from any assembly.
* `AddTemplateResolver` - We'll call you. Transmitly will evaluate your configured method and use the content you provided. Great for complex loading scenarios.

Need something specific? Head over to the [TemplateConfigurationExtension.cs](https://github.com/transmitly/transmitly/blob/9caf03d20cc4a2a59755837aa37fe75b31293740/src/Transmitly/Extensions/TemplateConfigurationExtensions.cs) file to learn how to implement your own content template registration.