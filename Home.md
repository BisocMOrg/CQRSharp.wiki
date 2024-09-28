# CQRSharp Wiki Documentation

Welcome to the **CQRSharp** documentation. This guide provides comprehensive information on using the CQRSharp CQRS framework in .NET applications.

---

## Introduction

**CQRSharp** is a lightweight, attribute-driven Command Query Responsibility Segregation (CQRS) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns using attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To begin using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
```
dotnet add package CQRSharp --version 1.1.3
```

or, via PM:

```
NuGet\Install-Package CQRSharp -Version 1.1.3
```

2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

Refer to the rest of the wiki for more assistance with using the project.