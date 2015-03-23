## Yelp

* [Service Principles](https://github.com/Yelp/service-principles)
* [Case study](http://www.infoq.com/news/2015/03/yelp-soa-break-monoliths)

## Shopify

[Shopify migration to Docker](http://www.shopify.com/technology/15563928-building-an-internal-cloud-with-docker-and-coreos)

## [SoundCloud](http://developers.soundcloud.com/blog/category/architecture)

“SoundCloud is an online audio distribution platform based in Berlin, Germany that enables its users to upload, record, promote and share their originally-created sounds. In July 2013, it had 40 million registered users and 200 million listeners”

- Transitioned internal to use public API in 2012
- Moved to Microservices post 2012- API + BoundedContext
- Driven by scalability
- No big-bang - keep existing code, new functions as microservices, refactor as necessary
  - Problem - almost all services dependent on original monolithic app
  - So moved to using Public API (rather than directly talking to Public but not Public Interface DB)
  - But microservices need to react to users - so consume events on AMQP bus - SemanticEvents and [EventSourcing](http://martinfowler.com/eaaDev/EventSourcing.html)
  - Realized needed a private API that was a superset of public API for features that didn't want to expose publicly (e.g., competitive imperatives) with authorization by OAuth to control what could be accessed internally on behalf of users
  - Split of monolithic by BoundedContext pattern to microservice
  - “write it in whatever you feel confident enough putting in production and being on-call for” ⇒ Cambrian Explosion with low bus-factor, so chosen pool of tools

## [Groupon](https://engineering.groupon.com/2013/misc/i-tier-dismantling-the-monoliths/)
“Groupon (a portmanteau derived from "group coupon") is a deal-of-the-day website that features discounted gift certificates usable at local or national companies.”

- Migration from monolithic Rails app to multiple node.js apps linked by “I-Tier” (Integration Tier)
- Mobile initially through API to backend - meant that adding functionality meant adding first to web, then adjust API, then add to Mobile. Extra work/cost. Groupon wanted to do both mobile (about 50%) and web with minimal effort
- Single codebase means everything has to change at same time - rollbacks roll back everything, not just broken bit

## [Amazon](http://highscalability.com/amazon-architecture)

- From one application plus back end to hundreds of individual services
- Initial scaling on backend databases, plus services interface to data
- Hard to scale because shared by many teams (?)
- Internally have to use services. WSDL, plus own encapsulation, transport mechanisms
- Small teams (8-10) people build new services - everything is a service
- Goals: shared-nothing, expect failures/chaos
- Predictors of results: enthusiasm, creativity, competence (all when hiring)
- No direct database access by clients - 1) coupling 2) can introduce abstractions, improvements, scaling without worrying about clients

## [Gilt](http://www.slideshare.net/LappleApple/gilt-from-monolith-ruby-app-to-micro-service-scala-service-architecture)

“Gilt is an online shopping website based in the United States”

- Initially single Rails app with database backend
- Difficult deployments, long integration cycles, hard to identify root causes
- Went to JVM, plus micro/macro services
- Still had monolithic apps - just now they were services
- Moved to microservices - empowerment, smaller scope, simpler/easier deployments and rollbacks
- Now 450 services (Jan 2014)
- Moved to Scala and Play (LOSA architecture - Lots of Small Apps)
- New challenges
  - Who owns this service?
  - Dev/integration environments
  - Monitoring
  - Deployments and testing
  - So moving to Docker to make deployment/testing/staging simpler
  - Third of services have own DB! (micro-DB pattern, MongoDB, Voldemort, Postgres)
  - Gilt [Schema Evolution Manager](https://github.com/gilt/schema-evolution-manager) to make schema changes like code, stored in Git, must be incremental, no rollbacks
  - Must invest in tools! Not straightforward

## [Netflix](http://techblog.netflix.com/2013/01/optimizing-netflix-api.html)

- API redesign - reduce “chattiness”, distribute API design across teams, mitigate deployment risks, distribute operations across development teams (own service endpoints) (goals)
- Web service endpoints dynamically defined at runtime
- Underlying API service layer common to all services, abstracts backend behind a “facade” (the pattern)
- Variable data through API - e.g., [YQL](http://developer.yahoo.com/yql/) and [OData](http://www.odata.org/), older Google [Partial Response](http://googlecode.blogspot.co.nz/2010/03/making-apis-faster-introducing-partial.html) (part of deprecated Google Data API) (similar in LinkedIn API: “field selectors”)

## 500px

- From monolithic Ruby-on-Rails to microservices
- Paul Osman, Director Platform Engineering