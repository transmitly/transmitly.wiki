## Description
Delivery strategies give you the power to customize how to interpret your communication configuration. Sending, handling errors, provider preferences, the list goes on. Out of the box, Transmtily comes with two different strategies:  "Any Match" & "First Match" strategies. The default being "Any Match". 

_Note: Pipeline strategies are applied per pipeline_ using the _[UsePipelineDeliveryStrategy](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/Configuration/Pipeline/DefaultPipelineProviderConfiguration.cs#L58-L62)_ or [PipelineDeliveryStrategyConfigurationExtensions.cs](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Configuration/Pipeline/Delivery/PipelineDeliveryStrategyConfigurationExtensions.cs) methods for the pipeline.

## Delivery Strategies
Any Match ([code](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/Configuration/Pipeline/Delivery/AnyMatchPipelineDeliveryStrategy.cs)|[diagram](https://github.com/transmitly/transmitly/wiki/Delivery-Strategies/_edit#any-match-delivery-strategy-sequence-diagram)) - Will loop through all of the available channel providers and channels. Any channel provider + channel that supports the context of the dispatch will attempt to dispatch the communication. If an exception is encountered the operation will exit and return the results up to the point of the exception.

First Match ([code](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/Configuration/Pipeline/Delivery/FirstMatchPipelineDeliveryStrategy.cs)) - Works just as Any match, with the exception that it will exit after the first matched (and successful) communication dispatch.

Note: Strategies do not have access to the full pipeline. The client will filter and enforce preferences and configuration restrictions prior to calling a delivery strategy. This information is reflected in a [channel/channel provider grouping](https://github.com/transmitly/transmitly/blob/f6474909362d18e29cfd3f1d4cbda4436ae1533a/src/Transmitly/ChannelProvider/ChannelChannelProviderGroup.cs) object. 

## Custom Delivery Strategy
As with many things Transmitly, you can extend or add functionality by creating your own DeliveryStrategy.
 * Inherit BasePipelineDeliveryStrategyProvider
 * Override the DispatchAsync method
 * Add it to your pipeline, UsePipelineDeliveryStrategy
 * If creating a library strategy provider - 
   * Create an extension around your provider. See [PipelineDeliveryStrategyConfigurationExtensions.cs](https://github.com/transmitly/transmitly/blob/main/src/Transmitly/Configuration/Pipeline/Delivery/PipelineDeliveryStrategyConfigurationExtensions.cs) for an example.



### Any Match Delivery Strategy Sequence Diagram
```mermaid
sequenceDiagram
    participant Client
    participant Any Match Strategy
    participant Channel
    participant Channel Provider


    Client->>Any Match Strategy: Dispatch Communication
    loop for each pair in Channel, Channel Provider Groups
        Any Match Strategy->>Channel: Get Channel from group
        loop for each channel provider client in Channel provider clients
            Any Match Strategy->>Channel Provider: Dispatch Communication
            Channel Provider-->>Any Match Strategy: store result(s)
            alt result is null or empty
                Any Match Strategy->>Any Match Strategy: Continue to next channel provider
            else result is not null or empty
                Any Match Strategy->>Any Match Strategy: Add result to result collection
                alt result contains an Exception
                    Any Match Strategy-->>Client: Return failed result
                    Note over Client: Exit from Dispatch Communciation
                else
                    Any Match Strategy->>Any Match Strategy: Continue to next Channel provider group
                end
            end
        end
    end
    Any Match Strategy-->>Client: Return dispatch results
```

