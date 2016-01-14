# Patterns

## [[Culture]]
  * [Crisp's lean dot game](http://blog.crisp.se/2014/04/03/peterantman/learning-flow-with-the-lean-dot-game#more-5703)
  * [[Lean Experiment Board|/uploads/experiment_board_files.zip]]
  * Value hypothesis - "whether it really delivers value to customers once they are using it" [Eric Reis]
  * Growth hypothesis - "how new customers will discover a product or service" [Eric Reis]

## Organisation
  * [Squads, Tribes, Chapters and Guilds](Squads-Tribes-Chapters-and-Guilds)
    * {{::squads-chapters-guilds-in-one-page.graffle.pdf|Squads, Tribes, Chapters, Guilds in one page}} from [[http://nomad8.com/squadschaptersguilds/|Nomad8]]
  * Communities of Practice (aka Guilds)

## Team formation
  * [Team SelfSelection](http://nomad8.com/team-self-selection-kit/)
  * [Premortem](premortem)
  * [Blameless Post-Mortems](http://www.infoq.com/news/2014/07/blameless-post-mortems?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global&utm_reader=feedly)
  * [Squad kick-offs](http://nomad8.com/how-we-kick-of-new-squads/)
  * [Agile values](http://blog.crisp.se/2012/01/27/yassalsundman/great-retrospectives) - list of values, rank first by importance, and then by how well applied
  * [Change management patterns](http://www.fearlesschangepatterns.com/uploads/FearlessChangeCards.pdf)
  * [[Agile retrospectives]]

## Architecture
  * [Flux](http://facebook.github.io/react/blog/2014/05/06/flux.html) (FaceBook unidirectional dataflow)
  * MVC
  * [http://12factor.net/](12factors) (Heroku guys)
  * [Must Ignore](http://www.martinfowler.com/articles/consumerDrivenContracts.html) pattern of extensibility - for forward and backward compatibility
  * [CQRS](http://martinfowler.com/bliki/CQRS.html) - data access - Command module (writes), Query (reads)
  * [OpenClosed](http://www.objectmentor.com/resources/articles/ocp.pdf) - "Software entities should be open for extension, but closed for modification" (Bertrand Meyer)
  * [BoundedContext](http://martinfowler.com/bliki/BoundedContext.html) - internally-consistent subdivisions of a domain e.g., CQRS, or domains evolving at different speeds
    * [Context Mapping](http://www.infoq.com/articles/ddd-contextmapping) process
  * [DependencyInjection](http://martinfowler.com/articles/injection.html) - insert dependencies at runtime
  * [Ambassador](https://docs.docker.com/articles/ambassador_pattern_linking/) - Docker service decoupling
  * [EventSourcing](http://martinfowler.com/eaaDev/EventSourcing.html)
  * [SemanticEvents](http://developers.soundcloud.com/blog/category/architecture)
  * [Architectural Epics](http://scaledagileframework.com/architectural-epic/) in Kanban
  * Four key traits of [Reactive](http://www.infoq.com/presentations/traits-reactive-applications) Apps: Event-Driven, Scalable, Resilient and Responsive, how they impact application design, how they interact, related technologies and techniques
  * Principles of [reactive](http://www.infoq.com/presentations/reactive-principles) applications, providing guidance on how to create reactive systems
  * [Anti-patterns for Microservices](http://www.infoq.com/presentations/7-sins-microservices)

## Design
  - Is-a (inheritance) vs has-a (e.g., instance variables, mixins)
  - Mixins - add common functionality, change API, without creating is-a relationships implied by inheritence
  - Decorator pattern - same API, change behaviour with pre-, post-processing
  - Visitor pattern
  - [Promises](https://blog.jcoglan.com/2013/03/30/callbacks-are-imperative-promises-are-functional-nodes-biggest-missed-opportunity/)
  - [SOLID](http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod) - Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion
  - [NoSQL](http://martinfowler.com/articles/nosqlKeyPoints.html) from Martin Fowler
  - [Elephant Carpaccio](https://docs.google.com/document/d/1TCuuu-8Mm14oxsOnlk8DqfZAA1cvtYu9WGv67Yj_sSk/pub) - splitting user stories into small vertical slices
  - [User Story slicing](http://www.ebgconsulting.com/Pubs/Articles/SlicingRequirementsForAgileSuccess_Gottesdiener-Gorman_August2010.pdf) - article - expand-then-contract pattern (take action, expand out, then select high value elements)
  - [Hamburger story slicing](http://gojko.net/2012/01/23/splitting-user-stories-the-hamburger-method/) - Gojko.net
  - [Fowler on Mocks vs Stubs](http://martinfowler.com/articles/mocksArentStubs.html) - Mocks are about behaviour (interface), Stubs measure state (content)