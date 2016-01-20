# Principles

  * Simplicity - Reddit database schema just key/value (in postgres), Netflix only uses public cloud (AWS)
  * Microservices = "Loosely-coupled service oriented architecture with bounded contexts" - Adrian Cockcroft
  * [Run your process like an open source project](http://tomayko.com/writings/adopt-an-open-source-process-constraints) (but not for product management or visioning)

# Penny game
  - [Capacity vs Output](http://spin.atomicobject.com/2016/01/19/penny-game-software-dev/)

# Estimating
  - Why we estimate
    - To know if stories need to be refactored/rewritten
    - External planning - what released when
    - To judge sprint content (if using sprints)
    - Might flush out risks if people disagree on story size
  - How to estimate
    - Effort vs value - estimate for a reason
    - Estimate vs Real thing - most accurate estimate is the thing itself. Maybe you should just do rather than estimating
    - Don't confuse map with territory - always uncertainty/risk
      - Forecasting gets harder the further out you look - little things easier, but then get uncertainties when accumulated ( f(x) + g(x) + ... error bars)
      - Unavoidable sources of inaccuracies - things change (people are busy, leave, problem changes, you learn more etc)
    - Group estimate likely better than single persons estimate, but some anti-patterns - methods to maximize benefit, minimize anti-patterns
      - Group estimates rely on shared context - needs to be established over time, or specifically before estimating (level setting)
        - Corollary - Don't expect consistency between groups (although some methods do try)
    - Reflect uncertainties in labels - gaps between labels increases as task gets bigger - match of uncertainty to size
      - keep estimates within an order of magnitude (e.g., 1-8) - beyond that people struggle
    - Methods
      - Expert opinion
      - Analogy
      - Disaggregation
      - Calculation or Formula (e.g., FunctionPoints) (generally too expensive for user stories)
  - Pre-reqs
    - Need stories defined enough that everyone shares a common understanding
    - Some baseline - "this story is a '3'" - to level-set

- Sources
    https://www.mountaingoatsoftware.com/system/asset/file/15/aep_sample.pdf
    http://bauer-information-technology.com/story-map_agile-estimation/

# Good practices

  * [Flux (FaceBook unidirectional dataflow)](http://facebook.github.io/react/blog/2014/05/06/flux.html) - simplifies service operational dependencies
  * [12factors (Heroku)](http://12factor.net/)
  * [MustIgnore](http://www.martinfowler.com/articles/consumerDrivenContracts.html) pattern for extensibility - for forward and backward compatibility
  * [OpenClosed](http://www.objectmentor.com/resources/articles/ocp.pdf) - "Software entities should be open for extension, but closed for modification" (Bertrand Meyer)
  * [BoundedContext](http://martinfowler.com/bliki/BoundedContext.html) - internally-consistent subdivisions of a domain e.g., CQRS, or domains evolving at different speeds
  * [Ambassador](https://docs.docker.com/articles/ambassador_pattern_linking/) - Docker service decoupling
  * [Chaos Monkey](https://github.com/Netflix/SimianArmy/wiki/Chaos-Monkey) - failures will happen - deal with it
  * CircuitBreaker pattern [NetFlix and Michael Nygard’s book “Release It! Design and Deploy Production-Ready Software”]
  * [Hypermedia API architecture](architectural-styles)
  * [EventSourcing](http://martinfowler.com/eaaDev/EventSourcing.html)
  * [SemanticEvents](http://developers.soundcloud.com/blog/category/architecture)
  * [Reactive Manifesto - event-driven, unblocking](http://www.reactivemanifesto.org/)
  * CRDT (Commutative or Context-free Replicated Data Type) - [original paper](https://hal.inria.fr/inria-00177693/document) - for strong eventual consistency e.g., [in SoundCloud](http://www.infoq.com/interviews/bourgon-crdt-go)

# Coding language popularity

  * On [GitHub](http://arstechnica.com/information-technology/2015/08/githubs-top-coding-languages-show-open-source-is-everywhere/)

# API

  * API Testing - [Dredd](http://dredd.readthedocs.org/en/latest/) (CI testing of docs in API Blueprint against implementation)
  * API Testing - [Runscope](http://thenewstack.io/new-tools-from-runscope-reflect-the-coming-ubiquity-of-microservices/)
  * Definition leaders - [API Blueprint](https://apiblueprint.org/), RAML, Swagger
  * Developer experience - [Moj.io and Automatic](http://arstechnica.com/cars/2015/06/automatic-and-mojio-bring-modern-luxury-gps-efficiency-to-15-year-old-clunkers/) - both with app stores and platforms for devs
  * [Automatic](https://developer.automatic.com/)
  * [Moj.io](https://developer.moj.io/)

# Thought leaders

  * [Adrian Cockcroft (ex-Netflix)](http://www.battery.com/our-team/member/adrian-cockcroft/)
  * [Stefan Tilkov](https://www.innoq.com/blog/st/)
  * [Jeremy Edberg (jedberg) (Netflix Reliability architect)] (https://www.youtube.com/watch?v=cCAO9moDucI)
  * [Udi Dahan](http://www.udidahan.com/) - SOA - service boundaries

# Case studies

  * [[Migration to microservices]]
  * [Mailchimp's ongoing redesign of their v2.0 API](http://devs.mailchimp.com/blog/taking-a-hard-look-at-api-v2-0/)
  * LinkedIn Mobile [follows](http://thenextweb.com/dd/2014/07/14/linkedin-behind-scenes-2) Google Chrome release train strategy
      * Release dates are set in stone (monthly)
      * A/B testing is harder as now only have a limited number of releases (unlike web app)
      * Similarly, can't do fail fast for same reason
      * Features ship turned off, are turned on remotely later (by Lix?)
      * Although all developers cram to make the train, turning-on/off removes risk of broken system
  * http://www.infoq.com/news/2013/12/api-orchestration-layer
  * http://www.infoq.com/news/2013/02/netflix-api-optimization
  * http://thenextweb.com/dd/2013/12/17/future-api-design-orchestration-layer/
  * [SOA at Credit Suisse](http://www.infoq.com/articles/service-oriented-architecture-at-credit-suisse)
  * [Netflix shuts down last of datacenters](http://arstechnica.com/information-technology/2015/08/netflix-shuts-down-its-last-data-center-but-still-runs-a-big-it-operation/) - but keeps content storage and CDN
  * [Scaling Uber](http://www.infoq.com/presentations/uber-scalability-arch)

# References

  * [API Academy - API architectural styles](http://www.apiacademy.co/lessons/api-design/web-api-architectural-styles)
  * [InfoQ SOA stream](http://www.infoq.com/soa)
  * [InfoQ API design stream](http://www.infoq.com/api-design/)
  * [ChallengePost - virtual hackathons and challenges](http://challengepost.com/)
  * [Programmable Web](http://www.programmableweb.com) - general API stuff
  * [The New Stack](http://thenewstack.io) - APIs and services
  * [SOA School](http://soaschool.com)
  * [Jeremy Edberg - video of presentation "Scalable Cloud Architectures"](https://www.youtube.com/watch?v=cCAO9moDucI)
  * ["The stunning scale of AWS and what it means for the future"](http://highscalability.com/blog/2015/1/12/the-stunning-scale-of-aws-and-what-it-means-for-the-future-o.html)
  * Cloud Computing Patterns : Fundamentals to Design, Build, and Manage Cloud Applications - Fehling, Christoph; Leymann, Frank; Retter, Ralph; Schupeck, Walter; Arbitter, Peter
  * [OASIS TOSCA standard - Topology and Orchestration](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=tosca)
  * [What do you need to know to be a Javascript developer?](https://news.ycombinator.com/item?id=9285826)
  * [Microsoft Research analysis of code quality practices](http://research.microsoft.com/en-us/news/features/nagappan-100609.aspx)
  * The limitations of Hackathons - [Why I don't like hackathons](http://infotrope.net/2014/11/28/why-i-dont-like-hackathons-by-alex-bayley-aged-39-12/)

# Books

  * Release It!: Design and Deploy Production-Ready Software - Michael Nygard
  * [[Leadership Agility]] - Joiner and Josephs
  * The Phoenix Project - Kim, Behr, and Spafford
  * Lean from the Trenches: Managing Large-Scale Projects with Kanban - Henrik Kniberg
  * Implementing Domain Driven Design - Vaughn Vernon
  * AntiFragile Software - Russ Miles [Kindle, from LeanPub]
    * Perfection is unknowable; instead, work out how best to live today (Stoicism)
    * Stressors (Taibi) improve software like weights improve muscles (e.g., innovation, wildly successful, system failures, not used enough, emergent reuse)
  * [Cultivating Communities of Practice - Wenger, McDermott and Snyder](cultivating-communities-of-practice)
  * [Software Architecture for Developers](https://leanpub.com/software-architecture-for-developers/read#leanpub-auto-documenting-software)
  * The Agile Samurai: How Agile Masters Deliver Great Software (recommended by [TradeMe](http://nomad8.com/9-agile-steps-that-injected-magic-into-our-project/))
  * [The Role of Leadership in Software Development - Mary Poppendieck](http://www.youtube.com/watch?v=ypEMdjslEOI)
  * [Continuous Delivery: Reliable Software Releases through Build, Test, and Deployment Automation](http://www.informit.com/store/continuous-delivery-reliable-software-releases-through-9780321601919) - Humble, Farley - discussion of Deployment patterns
  * Structured Analysis and Systems Specification - Tom DeMarco (1979) - for introduction of [cohesion](http://en.wikipedia.org/wiki/Cohesion_(computer_science))

# [[Architectural Styles]]
# [[Technologies]]