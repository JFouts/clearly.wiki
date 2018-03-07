# Domain Modeling
Domain Modeling is a library that is intended to facilitate Domain Driven Design (DDD) in .Net Core applications. The goal is to abstract the technical details associated with your application so that the application code focuses deeply on the business domain.


## Event Sourcing
### Event Store







#### Stream Naming Convention in Event Store
Determines how the stream name for an aggregate will be determined.

##### Literal Stream Naming
This will use the assembly type name as the stream category and follow with the aggregate's GUID.

For example the Question aggregate with id 00cb368e-2a38-4a85-b0dd-3d2136f851c1 would have the stream: Question-00cb368e-2a38-4a85-b0dd-3d2136f851c1

#### Event Type Naming Convention in Event Store
Determines how the determine the event type name for an event that is created on a stream. It is also used to determine the .NET type to deserialize an event into.

##### Fully Qualified Type Naming
The event name will be the fully qualified type name when it is stored on the event. This is useful when the consumer and the producer share type definitions. Using this method there is no need to specify any custom mapping for the deserialization as it will use the fully qualified type from the assembly.

For example the QuestionAsked event in the namespace Questionable.Events would be stored as: Questionable.Events.QuestionAsked

##### Literal Type Naming
The event name will be the name of the type when it is stored on the event. This is useful when the consumer and producer do not share type definitions. When using this method you are required to register all your events for them to be properly mapped during deserialization.

For example the QuestionAsked event in the namespace Questionable.Events would be stored as: QuestionAsked

##### Custom Type Name
The event name will be determined by a user defined mapping function on the type when it is stored on the event. This is useful when adapting non uniform type names to event types. When using this method you are required to provide a mapping function for your events to be properly mapped during serialization and deserialization.



## CRUD
### Mongo DB
### Cosmos DB
## Asp Net Core