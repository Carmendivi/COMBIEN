# Sequence diagram 4 - Estimate a price with no data (FR5)

```mermaid
sequenceDiagram
    actor User
    participant App as Web application
    participant Data as Price data
    participant Est as Estimation
    User->>App: Choose a trip
    App->>Data: findPrice(trip)
    Data-->>App: no price
    App->>Est: estimatePrice(trip)
    Est->>Data: Get known prices of nearby trips
    Data-->>Est: Known prices
    Est-->>App: Estimated price range
    App-->>User: Display the estimate, marked as estimated
```
