# Content Templates
Perhaps one of the things you will notice when getting started with Transmitly is that channel configuration uses templates for content. Going back to the quick start example, note the `AddStringTemplate` method used for each email part.

Using the `Add*Template` convention has a few advantages:
- Makes template-loading intent clear and consistent.
- Supports culture-aware templates via the optional culture parameter (default is invariant culture).
- Extensibility: add your own extension methods for application-specific template loading.

## Extensions
- `AddStringTemplate` - Inline string content.
- `AddEmbeddedResourceTemplate` - Load content from an embedded assembly resource.
- `AddTemplateResolver` - Resolve template content dynamically at runtime.

Need something specific? See [TemplateConfigurationExtensions.cs](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Extensions/TemplateConfigurationExtensions.cs) for extensibility patterns.
