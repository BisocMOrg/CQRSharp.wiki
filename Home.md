## Introduction

**CQRSharp** is a lightweight, attribute-driven CQRS (Command Query Responsibility Segregation) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns through attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To start using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.
