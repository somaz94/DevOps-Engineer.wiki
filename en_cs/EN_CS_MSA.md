# Q2: Microservice Architecture (MSA)

**Question**: Explain what MSA is and describe its pros and cons compared with monolithic architecture. Focus in particular on loose coupling, inter-service communication, and data management strategies.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **MSA** | Architecture that composes an application as a set of small, independently deployable services |
| **Loosely Coupled** | Loosely coupled structure that minimizes dependencies between services |
| **API Gateway** | Single entry point that routes client requests to each service |
| **Service Discovery** | Mechanism for dynamically locating service instances |
| **Circuit Breaker** | Pattern that blocks requests to a failed service to stop failures from propagating |
| **Saga Pattern** | Pattern that handles distributed transactions in an event-driven way |
| **Polyglot Persistence** | Strategy of choosing the best DB technology per service |

<br/>

## Monolithic vs Microservices

```
Monolithic:                        Microservices:
┌────────────────────────┐         ┌──────────┐ ┌──────────┐ ┌──────────┐
│   Single Application   │         │  User    │ │  Order   │ │  Payment │
│  - User Service        │         │  Service │ │  Service │ │  Service │
│  - Order Service       │   →     │  (Node)  │ │  (Java)  │ │ (Python) │
│  - Payment Service     │         │  UserDB  │ │  OrderDB │ │  PayDB   │
│  - Single Database     │         └──────────┘ └──────────┘ └──────────┘
└────────────────────────┘                   ↑ API Gateway ↑
```

<br/>

## Monolithic vs MSA Comparison

| Aspect | Monolithic | Microservices |
|--------|-----------|---------------|
| **Deployment** | Full redeploy | Independent deployment per service |
| **Scaling** | Vertical (Scale-Up) | Horizontal (Scale-Out) |
| **Tech Stack** | Single | Best fit can be chosen per service |
| **Failure Impact** | Entire system down | Only the specific service affected |
| **Early Development** | Fast (simple) | Slow (infrastructure setup needed) |
| **Ops Complexity** | Low | High (monitoring, logging, tracing) |
| **Data Consistency** | Strong consistency (ACID) | Eventual consistency (BASE) |

<br/>

## Inter-Service Communication

### Synchronous Communication

- **REST API**: Simple and intuitive. Risk of timeouts and Cascade Failure
- **gRPC**: Fast and Type-Safe, based on Protocol Buffers. Hard to debug

### Asynchronous Communication

- **Message Queue** (Kafka, RabbitMQ): Lowers coupling between services and isolates failures
- Downsides: complex message ordering/duplicate handling, Eventual Consistency

<br/>

## Data Management Strategy

### Database per Service

Each service owns its own DB (Polyglot Persistence).

- Pros: independent schema changes, fault isolation, optimal DB choice possible
- Cons: no JOIN → API composition needed, distributed transaction problems

### Saga Pattern (Distributed Transactions)

Each service performs a local transaction and triggers the next service via an event.
On failure, it rolls back with Compensating Transactions.

```
Create Order → Decrease Inventory → Process Payment
On failure: Payment Failed → Restore Inventory → Cancel Order
```

<br/>

## Essential MSA Patterns

| Pattern | Role |
|---------|------|
| **API Gateway** | Unifies routing, authentication/authorization, Rate Limiting, logging |
| **Service Discovery** | Dynamically locates service instances (Eureka, Consul) |
| **Circuit Breaker** | Blocks the failing service → Fallback response (Resilience4j) |
| **Distributed Tracing** | Traces request flow (Jaeger, Zipkin) |

<br/>

## Criteria for Adopting MSA

| Suitable | Not Suitable |
|----------|-------------|
| Specific features with surging traffic exist | Early-stage startup (fast prototyping needed) |
| Team of 10 or more | Team of 5 or fewer |
| Independent deployment cycles needed (once a day or more) | No DevOps infrastructure |

<br/>

→ [Back to List](EN_CS_Knowledge)
