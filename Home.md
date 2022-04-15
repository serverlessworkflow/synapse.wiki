<p align="center">
  <img src="https://github.com/serverlessworkflow/synapse/blob/main/assets/images/synapse-color.png" height="350px" alt="Synapse Logo"/>
</p>

1. [What is Synapse?](#what-is-synapse)
1. [Why Synapse?](#why-synapse)
1. [How does Synapse work?](#how-does-synapse-work)

# What is Synapse?

Synapse is a vendor-neutral, free, open-source, and community-driven Workflow Management System (WFMS) implementing the [Serverless Workflow specification](https://github.com/serverlessworkflow/specification).

## Serverless Workflow

CNCF Serverless Workflow defines a vendor-neutral, open-source, and fully community-driven ecosystem for defining and running DSL-based workflows that target the Serverless technology domain. 

As a technology agnostic DSL, it allows to describe complex workflows that can be carried accross platforms seeminglessly.

# Why Synapse?

- <u>Vendor-agnostic:</u> though initially created by [Neuroglia SRL](https://neuroglia.io), the project has been given to the [CNCF](https://www.cncf.io/) at its earliest stage
- <u>Cross-platform:</u> runs natively on `Windows`, `Linux`, `Mac OSX`, `Docker` and `Kubernetes`
- <u>No dependencies:</u> Synapse has NO dependency, aside from the database(s) you choose to use 
- <u>Design Patterns:</u> Synapse has been developped using modern design patterns such as [Domain Driven Design (DDD)](https://martinfowler.com/bliki/DomainDrivenDesign.html), [Command and Query Responsibility Seggregation (CQRS)](https://martinfowler.com/bliki/CQRS.html), [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html), [Flux/Redux](https://facebook.github.io/flux/docs/in-depth-overview/#:~:text=Flux%20is%20the%20application%20architecture,a%20lot%20of%20new%20code.), etc., which drastically improves both maintainability and performances, and which considerably reduces implementation efforts
- <u>Very fast:</u> unlike most if not all other runtimes, Synapse isolates a whole instance into a single process, instead of isolating all the activities the workflow is made out of, resulting in considerably faster execution time
- <u>Application Programing Interfaces (APIs):</u> Synapse exposes both `HTTP REST`, `GRPC` and `WebSocket` (SignalR) APIs to ensure fast, reliable and standardized communications
- <u>User Interfaces (UIs):</u> Synapse offers both a Dashboard Web Assembly (WASM) Single Page Application (SPA) and a Command Line Interface (CLI) to manage and monitor workflows
- <u>DSL driven:</u> last but not least, Synapse relies on the awesome and amazingly portable [Serverless Workflow DSL](https://github.com/serverlessworkflow/specification), ensuring cross-compatibility with any and all implementations of the specification

# How does Synapse work?

<p align="center">
  <img src="https://github.com/serverlessworkflow/synapse/blob/main/assets/images/app.diagram.png" alt="How does Synapse work?"/>
</p>

- Users or third party applications interact with Synapse using one of the Management APIs, should it be `HTTP REST`, `GRPC` or `Websocket`. Alternatively, they can delegate the API calls to the `CLI` or to the `Dashboard`
- Commands and queries are handled by the application. When a new workflow instance has been started, the application uses the configured Runtime Host to create an isolated computing unit - known as the worker - for its processing, should it be a process (when running natively), a container (when running on Docker) or a pod (when running on Kubernetes)
- The worker and the server communicate with each other in real time using the configured Runtime API, should it be `GRPC` or `Websocket`.
- When the workflow instance has been executed, its hosting computing unit is disposed of after collecting all relevent artifacts from it (logs, metrics, ...)
- Users or third party applications can monitor progress and changes via the Monitoring APIs, or by configuring a sink to which the application will publish [Cloud Events]()