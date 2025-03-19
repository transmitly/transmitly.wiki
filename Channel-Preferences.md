```mermaid
flowchart TD
    subgraph Channel Preferences 
      T1((Dispatch))
      Dec1{Has Allowed Channels?}
      P1[Filter Available Channels]
      P2[All Available Channels]
      Dec2{Identity Has Preferences?}
      Dec3{Is Filter Type?}
      P3[Filter Available Channels For Identity]
      P4[Sort Channels By Identity Preference]
      T2((Dispatch Strategy))
    end

    %% Edges
    %% Lines based on CSV:
    T1 --> Dec1
    Dec1 -- Yes --> P1
    Dec1 -- No --> P2
    P1 --> Dec2
    P2 --> Dec2
    Dec2 -- Yes --> Dec3
    Dec3 -- Yes --> P3
    Dec2 -- No --> T2
    Dec3 -- No --> P4
    P3 --> T2
    P4 --> T2
```