# CQRSharp Wiki Documentation

Welcome to the **CQRSharp** documentation. This guide provides comprehensive information on using the CQRSharp CQRS framework in .NET applications.

---

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Commands and Command Handlers](#commands-and-command-handlers)
  - [Commands](#commands)
  - [Command Handlers](#command-handlers)
- [Queries and Query Handlers](#queries-and-query-handlers)
  - [Queries](#queries)
  - [Query Handlers](#query-handlers)
- [Dispatcher](#dispatcher)
  - [Sending Commands](#sending-commands)
  - [Executing Queries](#executing-queries)
- [Attributes](#attributes)
  - [Overview](#overview-of-attributes)
  - [Pre-Command Attributes](#pre-command-attributes)
  - [Post-Command Attributes](#post-command-attributes)
  - [Using Attributes](#using-attributes)
- [Pipeline Behaviors](#pipeline-behaviors)
  - [Overview](#overview-of-pipeline-behaviors)
  - [Creating a Pipeline Behavior](#creating-a-pipeline-behavior)
  - [Registering Pipeline Behaviors](#registering-pipeline-behaviors)
- [Dependency Injection Registration](#dependency-injection-registration)
  - [Service Registration](#service-registration)
  - [Service Lifetimes and Scopes](#service-lifetimes-and-scopes)
    - [Handlers](#handlers)
    - [Dispatcher](#dispatcher-lifetime)
    - [Pipeline Behaviors](#pipeline-behaviors-lifetime)
    - [Attributes](#attributes-lifetime)
    - [Important Warnings](#important-warnings)
- [Examples](#examples)
  - [Defining a Command](#defining-a-command)
  - [Implementing a Command Handler](#implementing-a-command-handler)
  - [Defining a Query](#defining-a-query)
  - [Implementing a Query Handler](#implementing-a-query-handler)
  - [Creating a Pipeline Behavior](#creating-a-pipeline-behavior-example)
  - [Using Attributes](#using-attributes-example)
- [Best Practices](#best-practices)
- [FAQs](#faqs)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction

**CQRSharp** is a lightweight, attribute-driven Command Query Responsibility Segregation (CQRS) framework for .NET applications. It simplifies command and query handling by allowing developers to inject cross-cutting concerns using attributes and pipeline behaviors, promoting clean and maintainable code.

---

## Getting Started

To begin using CQRSharp in your project:

1. **Install the Package**: Add the CQRSharp NuGet package to your project.
2. **Configure Services**: Register the dispatcher, handlers, and pipeline behaviors in your dependency injection container.
3. **Define Commands and Queries**: Create your commands and queries by implementing the provided interfaces.
4. **Implement Handlers**: Write handlers that contain the logic for your commands and queries.
5. **Use the Dispatcher**: Inject and use the dispatcher to send commands and execute queries.

---

Refer to the rest of the wiki for more assistance with using the project.