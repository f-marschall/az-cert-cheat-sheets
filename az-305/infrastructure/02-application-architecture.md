# Design application architecture

## Messaging and events

| Requirement | Candidate |
|---|---|
| Durable business commands and competing consumers | Service Bus queue |
| Business messages delivered to independent subscribers | Service Bus topic and subscriptions |
| Notify subscribers that something happened | Event Grid |
| Ingest partitioned high-volume telemetry streams with replay | Event Hubs |
| Simple asynchronous work queue | Storage Queue |

- Use sessions when Service Bus processing requires ordered related messages.
- Design retries and dead-letter handling; consumers should tolerate duplicate delivery.
- Event Hubs is a stream, so independent consumers track their positions.
- **Exam trap:** A message broker does not by itself guarantee exactly-once business effects.

```mermaid
flowchart LR
  A[Order API] --> Q[Service Bus queue]
  Q --> W[Order workers]
  W --> D[Order database]
  W --> E[Event Grid: order completed]
  E --> N[Notification handler]
```

[Reference: messaging choices](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/messaging)

## APIs, configuration, and caching

| Requirement | Candidate |
|---|---|
| API policies, throttling, and a consistent gateway | API Management |
| Connector-based workflow integration | Logic Apps |
| Shared application settings and feature flags | App Configuration |
| Secrets, keys, and certificates | Key Vault |
| Shared low-latency application cache | Azure Managed Redis |

- API Management fronts backends; backend applications still perform domain authorization and processing.
- Use cache-aside for suitable reads: check cache, load from the source on a miss, then cache the result.
- Decide expiration and invalidation rules; avoid using cached values as the only durable record.
- Azure Cache for Redis is on a retirement path; use the [current migration guidance](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq) when interpreting older material.

## Automated deployment

- Use Bicep or Terraform for repeatable infrastructure and pipelines for application delivery.
- Use deployment slots, revisions, or staged releases where supported; validate health before increasing traffic.
- Plan database schema compatibility and rollback separately from code rollback.
- Keep credentials out of pipeline definitions; use identity federation where supported.

## Worked scenario

Checkout traffic spikes above worker capacity. Persist commands in a queue, scale consumers, and make processing idempotent. Return an accepted status only after durable acceptance; use a status API or notification for completion.

## Delivery semantics and failure handling

| Concern | Design response |
|---|---|
| A command is redelivered | Idempotency key and durable record of completed business work |
| Temporary dependency failure | Bounded retry with backoff and jitter |
| Persistent dependency failure | Circuit breaker and graceful failure/degradation |
| Poison message | Bounded delivery attempts, dead-lettering, and an operator workflow |
| Database update succeeds but event publication fails | Transactional outbox where applicable |
| Multi-step workflow partly succeeds | Compensating actions / saga-style coordination |

Service-level duplicate detection reduces some duplicates; it does not guarantee that an external payment is charged once. Recording a result and acknowledging a message must be designed around crash points.

Circuit breakers stop repeated calls to a failing dependency while probing for recovery. They complement retries: aggressively retrying a persistent failure can amplify the outage.

[Circuit breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) · [Compensating transactions](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)

## API gateway decisions

- Validate tokens and rate-limit callers at an appropriate gateway scope, while keeping resource-specific authorization in the backend.
- An API subscription key identifies a subscription; it is not a full replacement for user/workload authentication.
- Gateway policies can transform, cache, or route supported requests. Check policy order and whether authorization context affects cacheability.
- Gateway networking and resilience depend on tier; private backends need a supported connectivity design.
- Return clear asynchronous status semantics for long work rather than keeping every caller connected until processing finishes.

## Cache correctness exercise

Cache-aside reads load from the cache, then the source on a miss, and populate the cache. For a write, update the authoritative store and invalidate the affected cached entry. TTL limits staleness but does not guarantee immediate consistency.

Plan for concurrent cache misses, stale values, unavailable cache nodes, and keys shared across tenants. If all clients fall back to the database simultaneously, a cache outage can become a database outage. Apply load controls and consider whether stale reads are acceptable.

[Reference: cache-aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)

## Release and configuration boundaries

- Separate feature configuration from secrets; use versioned releases and record the configuration associated with each deployment.
- Blue-green swaps between prepared environments; canary delivery gradually increases exposure; rolling updates replace subsets of instances.
- A rollback must account for incompatible schema changes and already emitted messages. Use backward-compatible changes when old and new versions coexist.
- Pipeline credentials, artifact provenance, deployment permissions, and health gates are part of the deployment design.

## References

- [API Management](https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts)
- [App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview)
- [Cache-aside pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
