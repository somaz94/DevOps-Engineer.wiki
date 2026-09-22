# Q8 & Q9: Clean Architecture and 3-Tier Architecture

**Question**: Explain the layer structure of Clean Architecture. Also describe traditional 3-Tier Architecture and how the boundaries between layers have changed in modern web development.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **Clean Architecture** | Design methodology separating business logic from external interfaces |
| **Entities** | Core business rules layer (innermost) |
| **Use Cases** | Application business logic layer |
| **Interface Adapters** | Translation layer between use cases and external systems |
| **Frameworks & Drivers** | Outermost layer — databases, web frameworks, device drivers |
| **3-Tier Architecture** | Three-layer structure of Presentation, Application, and Data |
| **WAS** | Web Application Server — handles business logic and dynamic content |

<br/>

## Clean Architecture

Proposed by Robert C. Martin ("Uncle Bob"). Designed so that business logic works independently of frameworks, databases, and UIs.

```
        ┌─────────────────────────┐
        │   Frameworks & Drivers  │  ← DB, Web, UI, External APIs
        │  ┌───────────────────┐  │
        │  │ Interface Adapters│  │  ← Controller, Presenter, Gateway
        │  │  ┌─────────────┐  │  │
        │  │  │  Use Cases  │  │  │  ← Application business logic
        │  │  │  ┌───────┐  │  │  │
        │  │  │  │Entities│  │  │  │  ← Core business rules
        │  │  │  └───────┘  │  │  │
        │  │  └─────────────┘  │  │
        │  └───────────────────┘  │
        └─────────────────────────┘
```

### Core Principles

| Principle | Description |
|-----------|-------------|
| **Independence** | Business logic does not depend on UI, DB, or frameworks |
| **Testability** | Business logic can be tested alone, without external elements |
| **Readability** | Code structure with clear responsibilities per layer |

### Layer Structure

| Layer | Role |
|-------|------|
| **Entities** | Core business objects and rules |
| **Use Cases** | Implements business logic using Entities |
| **Interface Adapters** | Mediates between use cases and web, DB, and external systems |
| **Frameworks & Drivers** | Concrete tools such as databases, web frameworks, device drivers |

<br/>

## 3-Tier Architecture

### Traditional Structure

| Tier | Role |
|------|------|
| **Presentation Layer** | User interface — receives input, displays results |
| **Application Layer** | Business logic — processes commands, makes decisions |
| **Data Layer** | Database — stores and retrieves data |

### Traditional vs Modern Web Development Comparison

| Aspect | Traditional 3-Tier | Modern Web Development |
|--------|-------------------|----------------------|
| **Layer Separation** | Clear layer boundaries | Blurred boundaries — layers tend to merge |
| **Web Server** | Serves static content only | Serves both static and dynamic content |
| **App Server (WAS)** | Handles all business logic | Embedded in frameworks |
| **Scalability** | Add intermediary layers | Microservices, container-based horizontal scaling |
| **Example Technologies** | Apache + WebLogic + Oracle | Node.js, Spring Boot, Django |

> Modern frameworks (Spring Boot's embedded Tomcat, Node.js's built-in HTTP server) embed the application server, removing the need for a separate WAS. Django does not embed one and is deployed together with a lightweight WSGI server such as Gunicorn.

<br/>

→ [Back to List](EN_CS_Knowledge)
