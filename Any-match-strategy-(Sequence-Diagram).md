```mermaid
sequenceDiagram
    participant Client
    participant Any Match Strategy
    participant Channel
    participant Channel Provider
    participant Result

    Client->>Any Match Strategy: Dispatch Communication
    loop for each pair in Channel, Channel Provider Groups
        Any Match Strategy->>Channel: Get Channel from group
        loop for each channel provider client in Channel provider clients
            Any Match Strategy->>Channel Provider: Dispatch Communication
            Channel Provider-->>Any Match Strategy: store result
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