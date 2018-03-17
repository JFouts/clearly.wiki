>  A DDD aggregate is a cluster of domain objects that can be treated as a single unit. An example may be an order and its line-items, these will be separate objects, but it's useful to treat the order (together with its line items) as a single aggregate.
> *-Martain Fowler*

To create an aggregate you will inherit from `AggregateRoot`.

*Note: Currently it is enforced that all aggregates be identified by a GUID and have a default constructor.*

### Example

    public class Question : AggregateRoot
    {
      public Guid UserId { get; set; }
      public string Title { get; set; }
      public string Description { get; set; }
      public int Likes { get; set; }
      public bool HasAcceptedAnswer { get; set; }
      public Answer AcceptedAnswer { get; set; }
      public IList<Answer> Answers { get; set; } = new List<Answer>();
      public IList<Guid> LikedUsers { get; set; } = new List<Guid>();
      public IList<string> Tags { get; set; } = new List<string>();

      public class Answer
      {
        public Guid AnswerId { get; set; }
        public Guid UserId { get; set; }
        public string Description { get; set; }
      }
    }
_(The Question aggregate from the Questionable application.)_

## Loading Aggregates
Aggregates should always be loaded in their entirety prior to modifying it's state. This allows you to fully validate that no business rules are broken before and after the change is applied to the aggregate's state as well as allowing for to assert that the state of the aggregate has not changed since those validation have occurred. If it is a performance constrain to load the aggregate it is recommended that you reassess how your aggregate is stored or where the true aggregate root lies.

To load an aggregate into your application use an `IAggregateRepository<TAggregate>`. This will allow you to load either a new aggregate or load the state of an existing aggregate. 

### Example

    var question = await _aggregateRepository.RetrieveAsync(command.QuestionId);

_(Existing Aggregate)_

    var question = _aggregateRepository.Instantiate(command.QuestionId);

_(New Aggregate)_

### Exceptional Cases

* The requested Aggregate was not found. - The identifier for the Aggregate did not match any known Aggregate.
* The Aggregate that was requested to be created already exists. - A request was made to create a new Aggregate, but the identifier that was used already matches a known Aggregate.
* System error - A system related error occurred

## Modifying Aggregates



## Saving Aggregates

All aggregates loaded using `IAggregateRepository<TAggregate>` are wrapped in an `IAggregate<TAggregate>` to allow for the state changes on the aggregate to be saved back once processing is completed. Invoke the `SaveAsync` method on the `IAggregate<TAggregate>` to save any such changes.

### Example

    public async Task ExecuteAsync(AnswerQuestionCommand command)
    {
      var question = await _aggregateRepository.RetrieveAsync(command.QuestionId);
      // Processing Omitted
      await question.SaveAsync();
    }

### Exceptional Cases

* Aggregate already modified - The Aggregate has been modified since it was last retrieved
* System error - A system related error occurred

[Back to: Domain Modeling Basics](https://github.com/JFouts/domainmodeling/wiki/Domain-Modeling-Basics)