# Clean architecture
Clean architecture is a category of software design pattern for software architecture that follows the concepts of clean code and implements SOLID principles.

* Independent of Frameworks - Core should not be dependent on external frameworks such as Entity Framework
* Testable - The logic within Core can be tested independently of anything external, such as UI, databases, servers. Without external dependencies, the tests are very simple to write.
* Independent of UI - It is easy to swap out the Web UI for a Console UI, or Angular for Vue. Logic is contained within Core, so changing the UI will not impact logic.
* Independent of Database - Initially you might choose SQL Server or Oracle, but soon we will all be switching to Cosmos DB
* Independent of anything agency - Core simply doesn't know anything about the outside world

## Layers
  * Core
    * Application layer
      1. Cache
      2. CQRS
    * Domain layer
  * Infrastructure
    * Persistence layer
      1. EntityFramework
      2. Dapper
  * Presentation layer
    * API
      1. Endpoints
      2. Middleware
      3. Extensions

###  Domain layer
This and application layers are the centre of design. Domain are only objects (entities), which we want to store in same storage (f.e. sql server) Here is no logic applied, these are only recipes how should stored data look like.

### Application layer
Application layer tells us how should communication between core and the rest of application should look like. So here we have some interfaces whose implementation makes application functionalitz logic. But yet this layer doesn't know how those work. There are only interfaces, whose tell that here are some data.

Than there are services whose takes those provided data and with some implemented logic sends them to presentation layer, which is in this case API.

