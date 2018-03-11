
# Domain
The domain encapsulates your entire business model.

## Bounded Context
A self contained independent business unit. Typically any given bounded context is required for the Domain to properly function, however any other Bounded Context could operate independently without another.
 
### Command
An actor interacts with the Domain by issuing Commands. The Domain may reject a command if it does not satisfy the current business rules. It may also accept the command and in turn cause one or more Domain Events.
  
### Aggregate
A grouping of domain events, typically aligned with an instance of a set of domain object.

[Using Aggregates in Domain Modeling](https://github.com/JFouts/domainmodeling/wiki/Aggregate)

#### Domain Event
Something of significance that happened in the Domain. Associated with some Aggregate
   
##### Subscription
Listener to Domain Events
    
#### Event Sourced
Domain Events are recorded as the source of truth for the state of the Domain.
   
#### Object Sourced
Object representations of Aggregates are recorded the source of truth.
   
#### Relational
Relational tables representing Aggregates are recorded as the source of truth.

## Saga
Domain Events can cause other Domain Events depending on the current state of the Domain. These chains of Domain Events are referred to as Sagas.
 
## Model
A representation of the state of the Domain.
 
### Denormalizer
Creates a Model based on the current state of the Domain.
    
# Business Rules
    Given {State}
    When {Domain Event|Command}
    Then {Domain Event|Exception}

# Business Justification
    As an {Actor}
    I want {What}
    So that {Why}