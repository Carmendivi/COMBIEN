# Class diagram - Combien ?

```mermaid
classDiagram
    class User {
        +String name
        +String email
        +login()
        +proposePrice()
    }
    class ProposedPrice {
        +float amount
        +String transport
        +Date date
    }
    class Trip {
        +String departure
        +String destination
        +findPrice(transport)
        +estimatePrice()
        +adjustPrice(conditions)
    }
    class Price {
        +String transport
        +int minimum
        +int maximum
        +int answerCount
    }
    class Neighborhood {
        +String name
    }
    User "1" -- "0..*" ProposedPrice : proposes
    ProposedPrice "0..*" -- "1" Trip : concerns
    Trip "1" -- "0..*" Price : has
    Trip "*" -- "1" Neighborhood : departure
    Trip "*" -- "1" Neighborhood : destination
```
