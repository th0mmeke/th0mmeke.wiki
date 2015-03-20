## Trigger or event or Lambda-based

### Zapier
* Pre-built API integrations (300+) plus a developer platform to create others
* Based around triggers and actions, 
* Very similar to IFTTT: "Zap" = Recipe
* Triggers are polled (GET URL) or by [REST Hook](http://resthooks.org/docs/) (pattern - Zapier registers a callback)

### [IFTTT](http://ifttt.com)

* Recipes = If-this-then-that - triggers (if), actions (that)
* Channels = groups of triggers (e.g., new editors choice image) and actions (e.g., upload image)
* Triggers polled every 15 min or so
* Action -> Channel -> Trigger

### Stamplay

### AWS Lambda
* Lambda expressions, event-triggered, node.js (for now) (run in a standard Lambda AMI - ami-8786c6b7 plus node etc)
* Must be stateless (so can be scaled by AWS) and have no affinity
* Lambda function has associated definition of access and trust permissions
* Function is invoked either directly (from custom code by InvokeAsync method) or indirectly through AWS Kinesis
* Function is executed with parameters of triggering event (S3 Event structure), and context (callback, marked as done() when complete)

## Workflow-based
### [Effektif](http://www.effektif.com/) - “workflow simplified”
* Integration of SaaS verticals to give a new end-to-end service (BPM)
* BPMN-based
* Signavio a (the?) major investor

### [Signavio](http://www.signavio.com/)
* SaaS or on-premise BPMN 2.0 editor
* Recommend Effektiv, Camunda (open source), or SAP Netweaver workflow engines

### Google Cloud Dataflow
https://cloud.google.com/dataflow/java-sdk/designing-your-pipeline

* Pipelines
* PCollection collection class to describe data
* PTransform class describes a transformation
* Pipeline to describe sequence (linear) of transformations

### AWS Simple Workflow Service

* Programmatic service (not that simple...) to create, dispatch and manage workflows and manage state
* Framework (Java, Ruby) with standard objects/classes for programming tasks, dependencies/relationships and coordination
* Workflow Worker orchestrates workflow; Activities Workers do actual work (polling Workflow Worker for work)
* Data passed either by Promises from Activity Worker to Workflow Worker, or pointer to storage for larger data sets
* Execution can be async and/or concurrent
