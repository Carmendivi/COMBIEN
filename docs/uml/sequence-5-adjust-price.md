```mermaid
sequenceDiagram
    actor User
    participant App as Web application
    participant Data as Price data
    participant Adj as Adjustment
    User->>App: Choose a trip and enter the conditions (weather, time)
    App->>Data: findPrice(trip)
    Data-->>App: Base price range
    App->>Adj: adjustPrice(range, conditions)
    Adj-->>App: Adjusted price range
    App-->>User: Display the adjusted price
```
