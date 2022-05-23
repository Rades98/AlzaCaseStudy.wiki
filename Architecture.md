# Clean architecture
Clean architecture is a category of software design pattern for software architecture that follows the concepts of clean code and implements SOLID principles.

Solution is devided to separate parts (layers) which can be removed or changed with some new functionality easily.
  * Core
    * Application layer
      1. Cache
      2. CQRS
    * Domain layer
  * Infrastructure
    * Persistence layer
      1. EntityFramework
      2. Dapper
  * Presentation
    * API
      1. Endpoints
      2. Middleware
      3. Extensions
