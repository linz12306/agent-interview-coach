# Role Coverage and Project Mapping

Use this reference only after the target role is known. Select topics supported by the JD, resume, or likely role expectations; do not turn every row into a checklist.

## Frontend Engineer

- JavaScript and TypeScript: event loop, closures, type narrowing, modules, async behavior.
- Browser: rendering pipeline, caching, storage, networking, security, performance.
- Framework: component state, reactivity, routing, data fetching, SSR and hydration.
- Engineering: testing, observability, accessibility, build systems, delivery.
- Project mappings: virtual list -> rendering and complexity; state library -> consistency and update model; SSR -> hydration and caching.

## Backend Engineer

- Language and runtime: concurrency, memory, exceptions, collections, runtime behavior.
- Data: indexes, transactions, isolation, query plans, caching, consistency.
- Systems: networking, operating systems, distributed systems, queues, service design.
- Engineering: reliability, observability, security, testing, deployment.
- Project mappings: Redis -> cache consistency and hot keys; MQ -> delivery semantics and idempotency; database tuning -> indexes and query plans; microservices -> boundaries and distributed failure.

## AI Agent Engineer

- Agent loop: planning, tool choice, execution, observation, retries, stopping.
- Models and prompts: context selection, structured output, hallucination controls.
- Tools and MCP: schemas, permissions, auth, validation, side effects, failures.
- Reliability and evaluation: traces, golden tasks, regression, human review, safety.
- Project mappings: RAG -> retrieval and evaluation; tool calling -> schema validation and recovery; memory -> summarization and drift; workflow agent -> state and idempotency.

## Full-Stack Engineer

- Combine frontend and backend coverage around end-to-end ownership.
- Emphasize API contracts, authentication, data consistency, deployment, monitoring, and product tradeoffs.
- Project mappings: optimistic UI -> conflict handling; auth -> session/token security; BFF -> contract and ownership; deployment -> rollback and observability.

## Algorithm Engineer

- Foundations: data structures, complexity, probability, optimization, numerical stability.
- Machine learning: data, objectives, features, training, validation, leakage, drift.
- Serving: latency, throughput, batching, quantization, monitoring, rollback.
- Project mappings: ranking -> offline/online metrics; fine-tuning -> data quality and overfitting; inference optimization -> latency/accuracy tradeoff; recommendation -> bias and feedback loops.

## Mapping Rules

For each selected project technology:

1. Ask what the candidate used it for.
2. Identify one underlying principle that explains the design or observed behavior.
3. Ask one project-grounded fundamentals question.
4. Continue to tradeoffs or failure handling only when the answer warrants it.

Prefer one connected chain over unrelated trivia. Example:

```text
Resume evidence: used Redis for product detail caching
Project question: what data was cached and why?
Fundamentals link: cache-aside consistency
Deepening: stale data, invalidation, hot keys, fallback, measurement
```
