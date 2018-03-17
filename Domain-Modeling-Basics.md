
# Domain
The domain encapsulates your entire business model.

## Bounded Context
A self contained independent business unit. Typically any given bounded context is required for the Domain to properly function, however any other Bounded Context could operate independently without another. 

*For Example: In an eCommerce domain, the shipping and logistical distribution of a customer's order has independent concerns from the shopping experience the customer has when placing the order. That is a strong indication that these are separate bounded context, despite the fact that without both the eCommerce domain is not fully functioning.*

### Command
An actor interacts with the Domain by issuing Commands. The Domain may reject a command if it does not satisfy the current business rules. It may also accept the command and in turn cause one or more Domain Events.
  
### Aggregate
An aggregate is a model consisting of a grouping of domain objects (entities and or value objects). The aggregate is represented as a whole and is the single access point for the manipulation of the under lying domain objects. An Aggregate has an identifying value that is use to reference a particular aggregate throughout the domain. *For example: A Customer may be an aggregate in some domain, and each customer is referred to by their customer id number.*

When an event sourcing approach is taken, domain events occur in relation to a particular aggregate and the state of an aggregate is determined by replaying all such events.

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