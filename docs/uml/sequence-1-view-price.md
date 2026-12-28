# Sequence diagram 1 - View the fair price (FR1, FR2)

```mermaid
sequenceDiagram
    actor User
    participant App as Web application
    participant Data as Price data
    User->>App: Choose departure, destination and transport
    App->>Data: findPrice(departure, destination, transport)
    alt Price found
        Data-->>App: minimum and maximum
        App-->>User: Display the fair price range
    else No price found
        Data-->>App: no price
        App-->>User: Display No price yet
    end
```
