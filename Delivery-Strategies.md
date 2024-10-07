## Description
Delivery strategies give you the power to customize how to interpret your communication configuration. Sending, handling errors, provider preferences, the list goes on. Out of the box, Transmtily comes with two different strategies:  "Any Match" & "First Match" strategies. The default being "Any Match". 

_Note: Pipeline strategies are applied per pipeline_ using the _[UsePipelineDeliveryStrategy](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/Configuration/Pipeline/DefaultPipelineProviderConfiguration.cs#L58-L62)_ method for the pipeline.

## Delivery Strategies
Any Match - Will loop through all of the available channel providers and channels. Any channel provider + channel that supports the context of the dispatch will attempt to dispatch the communication. If an exception is encountered the operation will exit and return the results up to the point of the exception.

First Match - Works just as Any match, with the exception that it will exit after the first matched (and successful) communication dispatch.

Note: Strategies do not have access to the full pipeline. The client will filter and enforce preferences and configuration restrictions prior to calling a delivery strategy. This information is reflected in a [channel/channel provider grouping](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/ChannelProvider/ChannelChannelProviderGroup.cs) object. 

## Custom Delivery Strategy
As with many things Transmitly, you can extend or add functionality by creating your own DeliveryStrategy.
 * Inherit BasePipelineDeliveryStrategyProvider
 * Override the DispatchAsync method
 * Add it to your pipeline, UsePipelineDeliveryStrategy
 * If creating a library strategy provider - 
  * Create an extension around your provider. See [PipelineDeliveryStrategyConfigurationExtensions.cs](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Configuration/Pipeline/Delivery/PipelineDeliveryStrategyConfigurationExtensions.cs) for an example: 


