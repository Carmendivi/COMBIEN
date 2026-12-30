# Sequence diagram 2 - Propose a price paid (FR4)

```mermaid
sequenceDiagram
    actor User
    participant App as Web application
    participant Store as Database
    User->>App: Open the form to propose a price
    User->>App: Enter trip, transport and amount paid
    App->>App: Check that the data is valid
    alt Data is valid
        App->>Store: Save the proposed price
        Store-->>App: Saved
        App-->>User: Show a thank you message
    else Data is not valid
        App-->>User: Show an error message
    end
```
