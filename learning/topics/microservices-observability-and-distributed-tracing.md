# 🛰️ Microservices Observability & Distributed Tracing

### From “something feels slow” to “I know exactly where to look”

**Your route:** beginner intuition → engineering foundations → production decisions → senior interview practice  
**Study style:** short concepts · visual models · quick checks · hands-on drills · mock interview

> A distributed system is a story told by many services. Observability gives us the clues to put that story back together.

### Pick your way through

| If you have… | Start here |
|---|---|
| 10 minutes | Read the quick mental models, the trace example, and the one-page revision sheet. |
| 30 minutes | Study Levels 0–2 and sketch the checkout trace from memory. |
| A full session | Take one level at a time, do its exercises, then practice the question bank aloud. |

### How to read the labels

- **📘 Class notes** — ideas named in the supplied lecture summary or course syllabus.
- **🚀 Interview depth** — extra engineering detail for senior and FAANG-style interviews.
- **🔗 Bridge** — a connection to resilience, security, messaging, APIs, cloud, or SLOs.

> **The class starting point:** trace a request from the orchestrator through checkout, payment, and cart; let an SDK emit telemetry out of band; separate the data plane from its control plane. The syllabus places this in microservices, resilience, observability, and security. The rest of this guide builds from that base.

The class summary introduces distributed request tracing across an orchestration service and checkout, payment, and cart services; an SDK that emits telemetry out of band; and the control plane/data plane split. The syllabus situates this inside microservices, resilience, observability, and security, and names metrics, logs, traces, Prometheus, Grafana, SLI/SLO/SLA, case studies, and production monitoring. Everything beyond those points is identified as interview depth.

## Learning path

| Level | You should be able to… |
|---|---|
| 0 · Beginner | Explain why a request spanning services is hard to debug and define telemetry. |
| 1 · Foundations | Read a trace and distinguish metrics, logs, and traces. |
| 2 · Engineering | Explain spans, context propagation, SDKs, collectors, and OpenTelemetry. |
| 3 · Production | Choose sampling, secure telemetry, control cost, and instrument async work. |
| 4 · Senior | Design an observability platform and reason about outages, SLOs, and trade-offs. |
| 5 · Interview mastery | Lead a design discussion, make assumptions explicit, and defend failure behavior. |

## 1. Level 0 — Why observability exists

> **Big idea:** “The service is up” tells you almost nothing about whether the customer’s request worked.

### A simple picture

Imagine a restaurant with several stations. A customer places one order, but the host, kitchen, cashier, and delivery desk each see only their own work. If the meal is late, asking each station “Are you healthy?” does not tell you where the time went. You need a shared order identifier, timestamps at each handoff, and records of important events.

A microservice request has the same problem. One user action may cross a gateway, orchestrator, checkout service, payment service, inventory service, message broker, and several databases. Each component knows only part of the story. Observability is the ability to infer the system’s internal behavior from the information it emits.

**Telemetry** is that emitted information: metrics, logs, traces, and sometimes profiles, events, and exemplars. Telemetry is evidence, not a guarantee. It can be delayed, sampled, dropped, misconfigured, or misleading.

### Why one service’s logs are not enough

- Requests cross process and machine boundaries; local timestamps and request IDs may not line up.
- A single slow user request may be the sum of many individually healthy-looking calls.
- Retries and fan-out create multiple attempts and branches.
- Async work may happen seconds later or on a different host.
- A dependency can be healthy on average while a particular route, tenant, or region is failing.

### The three core signals

| Signal | Best question | Shape | Example |
|---|---|---|---|
| Metrics | “Is this happening, how often, and how bad?” | Numeric time series aggregated over time | Request rate, error ratio, p99 latency, queue depth |
| Logs | “What did this component say happened?” | Timestamped records, often with structured fields | Payment authorization rejected by provider |
| Traces | “Where did this particular operation spend time and fail?” | Causal tree/graph of timed operations | Checkout waited 700 ms on payment provider |

These signals complement each other. Metrics detect a broad symptom; traces localize a request path; logs explain an event in context. A metric alert can link to example traces, and a trace can link to relevant logs. None replaces the others.

**[Interview depth] Profiles** show where CPU or memory is spent inside a process. **Events** are discrete facts such as a deployment, failover, or feature flag change. **Exemplars** associate an aggregated metric observation with a representative trace ID.

### 🧠 A quick mental model

- Metrics are the **weather report**: broad, cheap, and trendable.
- Logs are the **incident diary**: detailed statements about events.
- Traces are the **trip itinerary**: a particular operation’s path and timing.

> **Tiny memory hook:** metrics tell you *where to look*; traces show you *which path to follow*; logs explain *what happened along the way*.

## 2. Level 1 — Distributed tracing fundamentals

> **Big idea:** a trace is the whole journey; spans are the stops and handoffs along the way.

### Trace, span, and context

A **trace** represents the work caused by one logical operation, such as “place order.” A **span** represents one timed operation within it: an incoming HTTP request, an outbound RPC, a database call, or a message processing attempt. A span typically contains:

- Trace ID: identifies the trace.
- Span ID: identifies this span.
- Parent span ID or a link: describes causal relationship.
- Start time and duration.
- Operation name and kind (server, client, producer, consumer, internal).
- Attributes: bounded key/value facts such as route template, region, or database system.
- Events: timestamped points within the span, such as an exception or retry.
- Status: success, error, or unset according to the instrumentation convention.

**Trace context** is the small set of identifiers and propagation metadata carried between components so they can attach their spans to the same trace. A trace is not necessarily a strict tree: asynchronous fan-in, batching, and work with multiple causes may be represented with span links.

### Example: checkout request

**Follow one order:** start at the gateway, follow the parent links, and look for the longest wait. In a real trace viewer, each bar is a span and horizontal length represents time.

```mermaid
flowchart LR
  U[User] --> G[API Gateway]
  G --> O[Orchestrator]
  O --> C[Checkout Service]
  C --> P[Payment Service]
  C --> I[Inventory Service]
  C --> Q[(Order DB)]
  O --> K[(Cart Service / DB)]
  C --> B[Order topic]
  B --> N[Notification Worker]
```

One trace may contain a gateway server span, orchestrator server span, checkout client/server spans, payment and inventory spans, and database client spans. Later, the notification worker may create a separate trace linked to the message-producing span, or continue the same trace if the operation’s lifetime and tracing backend support that clearly.

```text
Trace T: POST /orders  (total 920 ms)
 ├─ gateway.server                 10 ms
 └─ orchestrator.server           900 ms
     ├─ cart.client                 35 ms
     └─ checkout.server            820 ms
         ├─ payment.client         590 ms   ← likely bottleneck
         │   └─ payment.server     570 ms
         ├─ inventory.client       140 ms
         └─ order_db.query          45 ms
```

The diagram makes it possible to distinguish time spent waiting on a dependency from time spent inside the service. Parent duration is not necessarily the sum of child durations: children may overlap, work may be uninstrumented, and local processing may account for the remainder.

### Context propagation

At an incoming boundary, instrumentation extracts trace context from supported headers. It creates a server span, makes that span current while handling the request, and injects its context into outgoing HTTP, gRPC, or messaging headers. The downstream service extracts it and creates its own span with the proper parent or link.

W3C Trace Context is the common interoperable HTTP propagation standard. Its `traceparent` carries version, trace ID, parent span ID, and trace flags; `tracestate` carries optional vendor-specific state. Treat incoming context as untrusted input: validate it, avoid trusting sampling flags blindly, and do not use trace IDs as authentication or authorization.

Conceptual flow:

```text
extract inbound context → start server span → set active context
→ inject active context into downstream request → downstream extracts
→ creates child span → records and exports spans
```

Header names differ by protocol and instrumentation. Use one propagation standard consistently across services and gateways. Verify propagation through proxies, service meshes, language boundaries, and third-party clients; a trace ID in a log does not prove spans are correctly parented.

### Sync and async work

For synchronous HTTP/RPC, inject context into request metadata and extract it downstream. For queues and event streams, inject context into message headers or attributes, then extract at the consumer. The producer span describes publishing; the consumer span describes processing. A consumer can run much later, on another host, and retry the same message.

For batch processing, one consumer span may process many messages from different traces. Do not pretend there is one natural parent for all messages. Create a processing span and link it to each relevant message context when supported, or make a deliberate documented choice such as one span per message for small batches. Avoid creating thousands of spans for large batches without a cost and value analysis.

Retries should be visible as attempts, ideally with bounded attributes such as attempt number. Keep a stable message/operation correlation ID separate from trace context when business-level tracking is needed. Idempotency keys, order IDs, and trace IDs serve different purposes.

## 3. Level 2 — Instrumentation and OpenTelemetry

> **Big idea:** instrumentation creates the clues; the collector routes and prepares them; the backend stores and searches them.

### Instrumentation choices

1. **Auto-instrumentation** hooks common libraries and frameworks. It gives broad coverage quickly, but may miss business meaning or create noisy/high-cardinality attributes.
2. **Manual instrumentation** adds spans and attributes around meaningful operations such as “reserve inventory.” It provides intent, but requires discipline and review.
3. **Zero-code agents or sidecars** can attach instrumentation without editing application logic, but behavior and supported libraries vary.
4. **Service mesh instrumentation** can observe network-level requests, but usually cannot infer business operations, DB semantics, or application-level retries.

Use automatic instrumentation for standard boundaries and manual spans for important domain operations. Keep names stable and low-cardinality: `GET /orders/{orderId}` is preferable to embedding a literal order ID in the span name.

### OpenTelemetry (OTel)

OpenTelemetry is a vendor-neutral set of APIs, SDKs, semantic conventions, and protocol conventions for generating, processing, and exporting telemetry. It is not itself a tracing backend or dashboard.

- **API**: interfaces application code uses to create spans, meters, and logs.
- **SDK**: implementation that configures providers, processors, samplers, readers, and exporters.
- **Instrumentation libraries**: hooks for frameworks and clients.
- **OTLP**: OpenTelemetry Protocol for exporting telemetry.
- **Collector**: a separate service or agent that receives, processes, and exports telemetry.
- **Semantic conventions**: shared attribute names and meanings, improving cross-service consistency.

Avoid multiple competing global providers or exporters in one process. Configure resource attributes (service name, version, environment, region) consistently, and ensure instrumentation does not block user requests while exporting.

### SDK to collector pipeline

```mermaid
flowchart LR
  A[Application + OTel API/SDK] -->|OTLP| C[Collector agent or gateway]
  C --> P[Batch / filter / enrich / sample]
  P --> T[Trace backend]
  P --> M[Metrics backend]
  P --> L[Log backend]
```

> 📘 **Class notes:** an observability SDK attaches to services and emits telemetry out of band.  
> 🚀 **Interview depth:** the SDK records data in-process, then exports asynchronously or sends it to a local collector. “Out of band” keeps delivery off the business success path; it does not make telemetry free or harmless.

Important pipeline choices:

- In-process batching reduces network calls but consumes memory and can lose buffered data on crash.
- A local agent reduces application coupling, but adds a process/sidecar to operate.
- A gateway collector centralizes policy and routing, but needs capacity, redundancy, and backpressure controls.
- Tail sampling requires seeing complete traces, often through a collector tier that routes spans for a trace to the same sampler.

### What should be instrumented?

Instrument boundaries and meaningful work: inbound server requests, outbound HTTP/RPC calls, DB and cache calls, queue publish/consume, scheduled jobs, and domain-critical steps. Capture duration, outcome, dependency, and relevant bounded dimensions. Record exceptions safely, but avoid duplicating stack traces into every signal.

A useful span answers: **what operation, on what resource/dependency, with what outcome, and how long?** Avoid recording secrets, request bodies, full SQL with user data, and raw identifiers by default.

## 4. Level 3 — Metrics that make traces actionable

> **Big idea:** traces explain examples; metrics tell you how often the problem affects people.

### RED and USE

For request-driven services, RED is a practical dashboard starting point:

- **Rate**: requests per second.
- **Errors**: failures or rejected requests, with a precise definition.
- **Duration**: latency distribution, commonly histograms and percentiles.

For infrastructure resources, USE helps:

- **Utilization**: how busy is the resource?
- **Saturation**: how much queued or constrained work exists?
- **Errors**: resource-level failures.

Track dependency metrics too: connection pool wait, RPC timeout rate, database saturation, queue age, and retry volume. High average latency can hide tail behavior; look at p50/p95/p99 and request volume.

### Cardinality

Cardinality is the number of distinct combinations of metric label values or telemetry attributes. If every request adds a unique user ID, order ID, or URL, the number of time series can explode. This increases memory, indexing, query latency, storage, and cost. High-cardinality labels are a common monitoring failure.

Use route templates (`/users/{id}`), bounded status codes, and bounded regions/tiers. Put unique identifiers in sampled traces or structured logs only when justified, protected, and queryable. Never label a metric by a raw trace ID. Define attribute allowlists and limits, and monitor dropped/overflowed telemetry.

### Sampling

Sampling reduces storage and processing cost by retaining only some traces. It creates a trade-off: less cost and noise, but a chance of missing the unusual failure.

- **Head sampling** decides near trace start. It is fast and simple; all spans can follow the same decision, but it cannot know whether the trace later contains an error or slow operation.
- **Parent-based sampling** usually respects an upstream decision so a distributed trace remains coherent. At trust boundaries, validate or override untrusted decisions.
- **Tail sampling** decides after observing more/all of a trace, so policies can keep errors, slow traces, or selected tenants. It needs buffering, trace-aware routing, and sufficient collector memory; overload can lose data.
- **Always-on for selected critical flows** or elevated sampling during incidents can preserve important evidence, at increased cost.

Sampling percentages are not a substitute for good metrics. Metrics should generally retain aggregate service behavior; sampled traces help explain examples. Record sampling decisions and understand that a missing trace does not prove that an operation did not happen.

Sampling design questions:

1. What traffic classes must be retained (errors, high latency, regulated flows)?
2. Is the decision made before or after outcome is known?
3. Can all spans of a trace reach the same decision-maker?
4. What is the maximum buffering delay and memory footprint?
5. What happens when the collector is overloaded?

### Telemetry cost and budgets

Cost is driven by request volume, span count and size, log volume, retention, indexing, query workload, and cardinality—not only sampling rate. Budget with representative peak traffic, retries, fan-out, payload sizes, and retention tiers. Control cost with sampling, aggregation, filters, attribute limits, retention tiers, and useful instrumentation. Avoid dropping all telemetry at the application layer without a signal that the drop occurred.

## 5. Service maps and diagnosis

> **When the page goes red:** start with the user impact, then follow evidence inward.

A service map summarizes observed dependencies and traffic. It can show calls from gateway to checkout to payment, with volume, latency, and errors. It is useful for discovering dependencies and locating changes, but it is an inferred view: missing instrumentation, proxies, async boundaries, and low traffic can make it incomplete or misleading.

Use maps alongside ownership metadata, deployment versions, and traces. A service map is not a substitute for a service catalog or an architecture diagram; one describes observed traffic, the other intended ownership/design.

### A practical incident workflow

1. Start with a user-facing SLI and confirm scope: route, region, tenant class, and start time.
2. Check recent deployments, configuration changes, traffic shifts, and dependency health.
3. Break down latency/error metrics by bounded dimensions.
4. Open representative failing/slow traces; compare with healthy traces.
5. Identify whether the delay is local, dependency wait, queueing, retry amplification, or missing instrumentation.
6. Check related structured logs and resource/saturation metrics.
7. Mitigate first when needed; then investigate root cause. Confirm recovery via SLI, not merely “service is green.”
8. Preserve a timeline and add instrumentation or alerts only when they close a real diagnostic gap.

## 6. Control plane vs data plane

> 📘 **Class notes:** separate live user operations from orchestration, configuration, and health monitoring. The **data plane** handles application traffic and business operations. The **control plane** configures, discovers, observes, and coordinates the system. Here, requests are data-plane traffic; collectors, policy, dashboards, and alert evaluation form observability infrastructure.

```mermaid
flowchart TB
  subgraph DP[Application data plane]
    U[Users] --> GW[Gateway]
    GW --> S1[Services]
    S1 --> DB[(Databases)]
    S1 --> MQ[Message broker]
  end
  subgraph OP[Observability and control plane]
    SDK[SDKs / agents] --> COL[Collectors]
    COL --> BE[Telemetry backends]
    BE --> DASH[Dashboards and alerts]
    CFG[Config / sampling policy] --> SDK
    CFG --> COL
  end
  S1 -. telemetry .-> SDK
```

The separation reduces coupling, but the planes are not magically independent: telemetry can consume CPU, memory, network, file descriptors, or collector capacity; a shared cloud/network failure can affect both. Design graceful degradation so a telemetry backend outage does not take down checkout. Bound buffers, use timeouts, drop lower-priority telemetry under pressure, and expose dropped-data metrics through an independent path where feasible.

## 7. SLOs, alerting, and operational decisions

> **Think like an operator:** page on user harm; use traces to find the cause.

An **SLI** is a measured indicator of service behavior (for example, successful checkout requests under 500 ms). An **SLO** is a target over a window (for example, 99.9% of eligible checkouts meet the latency and success criteria in 28 days). An **SLA** is an external commitment, often with business consequences. Define the eligible population, window, aggregation, exclusions, and source of truth.

Good SLOs measure user outcomes rather than internal component health alone. A service can have healthy CPU and still violate an SLO due to a downstream timeout. Tracing helps explain SLO misses; it is rarely itself the SLI because sampling can bias the population.

An **error budget** is the tolerated unreliability implied by an SLO. Burn-rate alerts detect when the budget is being consumed too quickly. Alert on actionable symptoms with an owner and response path. Avoid paging on every error, every pod restart, or a noisy metric without user impact. Use dashboards for context and pages for urgent action.

Example: if the checkout SLO is 99.9% successful requests per rolling 28 days, define whether a timeout is failed, how retries count, and whether synthetic checks are included. A fast burn may warrant rollback or traffic reduction; a slow burn may prompt a ticket. Tie response to the actual service objective and business criticality.

**[Bridge]** Resilience features (timeouts, retries with backoff/jitter, circuit breakers, bulkheads, graceful degradation) should be observable. Measure attempts as well as logical requests: retries can make dependency request rate much higher than user traffic and hide a failure if only final outcomes are counted.

## 8. Failure modes and resilience

> **Production rule:** the monitoring system must fail more gently than the system it monitors.

### Application and instrumentation failures

- Missing propagation at a gateway or client creates disconnected traces.
- Incorrect parent-child relationships create misleading critical paths.
- Unsynchronized clocks make cross-host wall-clock comparisons unreliable; use durations and causal IDs, and remember clock skew.
- Bad span names/attributes create high cardinality or expose sensitive values.
- Blocking exporters or unbounded queues slow the business request or exhaust memory.
- Exceptions are swallowed or marked success, corrupting error analysis.
- Sampling decisions differ between services, splitting traces.
- Async context is lost between thread pools, callbacks, coroutine/task boundaries, or queue consumers.

### Observability platform failures

- Collector/backend outage causes buffers to fill and telemetry to drop.
- Retry storms from exporters add load to an already failing network/backend.
- Tail sampling buffers overflow, especially during high-volume incidents.
- A shared cluster, credentials, or network outage removes both telemetry and control visibility.
- A telemetry flood from one tenant/service starves other data.
- Schema or semantic convention drift makes dashboards inconsistent.

### Design for graceful failure

- Make export non-blocking and bounded; define drop policy and expose health.
- Apply timeouts, capped retries with jitter, backpressure, and circuit breaking to export paths.
- Prioritize critical telemetry; avoid infinite queues or synchronous backend calls.
- Keep a minimal independent health signal where practical.
- Test collector/backend unavailability and traffic spikes.
- Document what telemetry is lost under each failure and how responders can proceed.

## 9. Security, privacy, and governance

> **Privacy check:** if an attribute is not needed to answer an operational question, leave it out.

Telemetry can contain credentials, personal data, payment details, URLs, SQL, headers, stack traces, and business secrets. Treat it as production data with explicit ownership, access controls, retention, encryption in transit/at rest, and auditability.

Practical controls:

- Allowlist attributes; redact secrets at source and collector; do not rely on dashboards to hide them.
- Avoid request/response bodies and authorization headers by default.
- Use route templates and pseudonymous or short-lived identifiers only when necessary.
- Separate tenant-level access where required; enforce backend RBAC.
- Set retention and deletion policies to match business and regulatory requirements.
- Limit who can query raw telemetry and export it.
- Validate incoming trace context and sampling flags; never use trace context to grant access.
- Review telemetry changes like schema/API changes; test for accidental PII capture.

> 🔗 **Bridge to the syllabus:** OAuth 2.0, OIDC, mTLS, zero trust, GDPR, SOC 2, and HIPAA all connect to telemetry governance. Observability needs its own access controls, encryption, data minimization, and retention. Requirements depend on the data and jurisdiction; a product checkbox alone does not establish compliance.

## 10. Implementation patterns and examples

> **Build it in layers:** automatic spans for standard boundaries; manual spans where business meaning matters.

### Instrumenting a request boundary

Language-neutral outline:

```text
on_request(request):
  context = extract_trace_context(request.headers)
  span = tracer.start_span(
      name = stable_route_template(request),
      kind = SERVER,
      parent = context,
      attributes = {http.request.method, http.route, service.name})
  with span as active:
    try:
      response = handle_request(request)
      record bounded status code and outcome
      return response
    except expected_error as e:
      record safe error type; mark error per policy
      raise
    finally:
      end span
```

The actual OTel API differs by language. Prefer supported framework instrumentation for protocol semantics, then add manual spans around business operations. Do not duplicate server spans manually if auto-instrumentation already creates them.

### Outbound dependency call

Use client instrumentation to create a client span and inject current context into headers. Set a timeout. Record dependency name and operation, not raw secrets or user IDs. Record retry attempts and final outcome. Make sure the client span is a child of the active server/business span.

### Queue consumer

Extract context from message headers; create a consumer/process span and link to producer context as appropriate. Include queue/topic and bounded consumer group, message outcome, and attempt number. Do not put the entire message body into span attributes. For batch consumers, consider links and bounded batch size rather than one giant synthetic parent.

### Correlation IDs

Trace IDs help connect telemetry for a technical operation. A request ID can be useful for support and may exist independently of tracing. A business ID (order ID) tracks a business entity. Keep purposes distinct, control access to business identifiers, and do not assume a trace is retained forever.

## 11. Common pitfalls and better habits

> **Quick self-check:** if the trace is noisy, expensive, or exposes sensitive data, more telemetry is making the system harder to operate.

| Pitfall | Why it hurts | Better habit |
|---|---|---|
| “We have logs, so we have observability.” | Logs alone rarely reveal cross-service causality or aggregate behavior. | Combine metrics, traces, and structured logs around user outcomes. |
| One span per tiny function | Noise, cost, and unreadable traces. | Span meaningful boundaries and operations. |
| Dynamic span names | Huge indexes and hard-to-aggregate views. | Use stable operation names and route templates. |
| User/order IDs as metric labels | Unbounded time-series growth. | Keep metrics bounded; place carefully chosen IDs in protected traces/logs. |
| 100% trace retention forever | High cost and often unnecessary. | Choose intentional head/tail policies and retention tiers. |
| Assuming missing trace means missing request | Sampling, propagation, and exporter loss can hide it. | Use metrics/business records as population truth; inspect drop and sampling data. |
| Blindly trusting remote sampling flags | External callers can inflate telemetry volume or bias data. | Validate at trust boundaries and set local policy. |
| Using trace ID as idempotency key | Trace retention/retry semantics differ from business correctness. | Use explicit idempotency and business correlation keys. |
| Retrying telemetry forever | Can amplify backend/network outages. | Bound retries, queue size, and export time; allow controlled loss. |
| Treating service map as ground truth | It shows observed traffic, not every intended dependency. | Combine it with ownership/catalog and architecture data. |
| Alerting on infrastructure only | Healthy hosts may still deliver a broken user experience. | Alert on user-facing SLOs, then use component telemetry to diagnose. |

## 12. Production design trade-offs

> **There is no universal sampling percentage.** Start from the question you need to answer, then fit the policy to traffic, budget, and failure behavior.

| Choice | Benefit | Cost / risk | Use when… |
|---|---|---|---|
| Head sampling | Simple, low overhead, coherent early decision | Cannot select based on eventual error/latency | Large steady traffic and broad representative traces are enough |
| Tail sampling | Keep rare failures and slow traces | Buffering, routing complexity, memory pressure | Diagnostic value of rare traces justifies platform complexity |
| SDK direct export | Fewer components | App couples to endpoints/config; burst traffic can affect apps | Small/simple deployments with strict bounds |
| Local collector agent | Local buffering and central policy | More moving parts per host/pod | Kubernetes/VM fleets needing isolation and shared policy |
| Collector gateway | Central routing and tail sampling | Hotspots and failure domain if poorly sized | Central processing, policy, or multi-backend routing is needed |
| More attributes | Better filtering/debugging | Privacy, cardinality, storage costs | Attribute has clear diagnostic value and bounded values |
| More instrumentation | Better diagnosis | CPU, span volume, maintenance | Added spans answer a real operational question |
| Vendor-specific features | Rich capabilities | Lock-in and migration burden | Benefits justify abstraction boundary and portability plan |

There is no universal sampling percentage or retention duration. Estimate with real traffic and trace shape, benchmark overhead, define critical journeys, and revisit after incidents.

## 13. Observability platform design exercise

> 🏗️ **Your turn:** sketch the architecture before reading the outline. Mark where sampling happens and what checkout does if every telemetry backend disappears.

### Prompt

Design observability for an e-commerce platform with 400 services, 100k requests/second peak, synchronous checkout, Kafka-based order events, three regions, and a strict requirement that telemetry failure must not break purchases. Operators need SLO dashboards, rare-error traces, and tenant-safe diagnostic access.

### A senior-level answer outline

Treat this as a conversation, not a checklist recital. Start with user needs, then draw the flow, then defend the trade-offs.

1. **Clarify needs:** critical journeys, latency/error targets, peak vs average traffic, compliance/data classes, retention, access model, acceptable telemetry loss, and existing languages/backends.
2. **Instrument consistently:** OTel libraries/agents, common resource attributes, semantic conventions, gateway propagation, HTTP/gRPC/DB/queue boundaries, manual spans for checkout/order operations.
3. **Separate signals:** metrics for service-level populations/SLOs, traces for causal samples, structured logs for events. Use exemplars and trace/log correlation.
4. **Pipeline:** app SDK with bounded non-blocking batch to local agent/collector; gateway tier for policy, filtering, enrichment, sampling, routing; region-aware backends or resilient regional buffers.
5. **Sampling:** head sampling for broad baseline; tail sampling selectively retain errors/slow critical traces. Ensure trace-aware routing. Protect buffers during traffic spikes and define fallback policy if tail sampler unavailable.
6. **Async semantics:** propagate context through Kafka headers; consumer spans/links; trace retries and dead-letter flow; use business IDs separately.
7. **SLOs/alerts:** checkout user outcome and latency SLOs; burn-rate pages; dependency dashboards; queue age and retry amplification alerts. Avoid using sampled traces as SLI denominator.
8. **Cost/cardinality:** route templates, bounded labels, attribute allowlists, span limits, sampling and retention tiers; forecast at peak and protect against tenant cardinality abuse.
9. **Security:** redact at source, encrypt, RBAC, tenant boundaries, retention/deletion, audited access; do not record payloads or secrets.
10. **Failure behavior:** non-blocking export, bounded queues, timeouts/backoff, drop low-priority telemetry under pressure, monitor drops, test collector and backend outages.
11. **Rollout:** pilot a critical path, validate end-to-end propagation and overhead, compare trace-based timings with request metrics, then expand by service tier and ownership.

### Architecture sketch

```mermaid
flowchart LR
  subgraph R1[Region 1]
    APP[Services + SDKs] --> AG[Local collectors]
    AG --> GW[Regional collector gateways]
    APP --> BUS[Kafka with trace headers]
    BUS --> WORK[Consumers + SDKs]
    WORK --> AG
  end
  GW --> PROC[Filter / enrich / tail sample / route]
  PROC --> MET[Metrics store]
  PROC --> TR[Trace store]
  PROC --> LOG[Log store]
  MET --> OBS[Dashboards / SLO alerts]
  TR --> OBS
  LOG --> OBS
  POLICY[Config and sampling policy] --> AG
  POLICY --> GW
```

The diagram is a starting point, not a vendor prescription. A real answer should discuss regional failure domains, capacity sizing, identity/access, backend tenancy, and operational ownership.

## 14. Interview questions with model answers

> 🎤 **Practice out loud:** answer in your own words first. A strong answer explains the *why*, gives an example, and names a limitation.

### Beginner

**Q1. What is distributed tracing?**  
It records timed operations across services and connects them through propagated context, allowing us to inspect one logical request’s path, dependencies, and latency. A trace contains spans; it complements aggregate metrics and event-focused logs.

**Q2. When do you use metrics, logs, or traces?**  
Metrics identify population-level symptoms and trends. Traces explain the path and timing of selected operations. Logs capture detailed events. I use metrics to detect and measure impact, traces to localize causal delay, and logs to inspect the relevant event details.

**Q3. What is a span?**  
A timed operation with an ID, trace relationship, name, start/duration, attributes, events, and outcome. Examples include a server request, client RPC, database operation, or message processing attempt.

### Intermediate

**Q4. How does trace context cross service boundaries?**  
The caller injects a standard context such as W3C Trace Context into HTTP/RPC metadata or message headers. The receiver extracts it and creates a related span. Instrumentation must preserve context through gateways, thread/task boundaries, and brokers. Trace IDs are correlation metadata, never authorization.

**Q5. How do you trace Kafka work?**  
Inject context into message headers at publish, extract on consume, create consumer/process spans, and record bounded topic/group/outcome/attempt attributes. For batches or multiple causal messages, use span links or a carefully documented model. Track retries and dead-letter processing, and keep order IDs separate from trace IDs.

**Q6. Explain head vs tail sampling.**  
Head sampling decides near the start and is cheap but cannot know future outcome. Tail sampling decides after seeing a trace and can retain errors or slow operations, but needs buffering and trace-aware routing. I usually keep metrics unsampled for SLOs and use a deliberate trace policy aligned to cost and diagnostic needs.

**Q7. Why is high cardinality a problem?**  
Each unique label combination can create another metric series and index burden. Unique user or order IDs create unbounded combinations, increasing cost and slowing queries. Keep metric labels bounded; use controlled trace/log attributes for selected diagnostic identifiers.

### Advanced / senior

**Q8. The checkout p99 doubled, but CPU is normal. How do you investigate?**  
Confirm the user-facing SLI, affected route/region/time, and deployment/change timeline. Break down latency by bounded dimensions and inspect representative slow traces against healthy ones. Determine whether time is spent waiting on payment, DB, queueing, retries, or uninstrumented local work. Check dependency saturation, connection pools, timeout/retry behavior, and logs. Mitigate based on evidence and confirm recovery via the SLI.

**Q9. How do you ensure telemetry outages cannot take down checkout?**  
Export asynchronously with bounded buffers and strict timeouts; cap retries with jitter; define which data to drop first; avoid synchronous dependence on a remote backend. Monitor collector health and dropped data separately where feasible. Test backend and network outages under peak load and validate application latency/memory remain within budget.

**Q10. A gateway accepts external trace headers. What risks do you consider?**  
An attacker could force excessive sampling, create misleading trace relationships, or inject oversized/invalid metadata. Validate format and length, apply local sampling policy at the trust boundary, cap attributes, and never use trace context for identity or access. Preserve a new local root or link when external context is not trusted, according to policy.

**Q11. Why might trace durations disagree with request latency metrics?**  
Metrics may measure at a different boundary, traces may be sampled or incomplete, clocks can skew, async work may not be included, and child spans may overlap. Instrumentation filters and retries can also change what is counted. Define the metric boundary, compare the same request population where possible, and treat traces as diagnostic evidence rather than population truth.

**Q12. How would you select a tail sampling policy?**  
Start from diagnostic questions and budget: retain errors, slow critical flows, selected low-volume services, and a baseline representative sample. Route spans by trace ID to the same sampler, size buffers using peak span rate and decision window, define overflow behavior, and measure retained/drop rates. Keep SLO metrics independent from trace sampling.

**Q13. How do you prevent PII leakage?**  
Minimize at instrumentation source, use allowlists and route templates, redact centrally as defense in depth, restrict raw-data access, encrypt, set retention/deletion controls, and test instrumentation for forbidden fields. Avoid bodies, secrets, and raw identifiers by default; apply tenant-aware access controls.

**Q14. What is the difference between control plane and data plane here?**  
The application data plane handles live business requests and messages. The observability/control plane configures instrumentation and collectors, processes telemetry, and provides dashboards and alerts. They should have failure isolation, but telemetry still consumes shared resources, so export must be bounded and non-blocking.

**Q15. How do observability and SLOs relate?**  
SLIs and SLOs define the user outcome and target; metrics provide the population-level measurement and burn alerts. Traces and logs diagnose violations. Because traces are sampled and may be missing, they should not normally be the denominator for a reliability SLO.

## 15. Hands-on exercises

Complete these in order. Use any language/framework; pseudocode is acceptable where setup is unavailable. Try each prompt before opening the check below it. If you can explain the check without peeking, move on.

### Exercise A — Draw the causal path

For a “place order” request, draw gateway → orchestrator → checkout → payment/inventory → database and an order-event consumer. Mark server/client/producer/consumer spans, context headers, and where a trace link may be better than a parent.

**Check:** Every synchronous hop has a propagation story. Async processing has a consumer span. Business IDs are not confused with trace IDs.

### Exercise B — Debug a slow trace

Given a 1.4-second checkout trace: gateway 12 ms, cart 60 ms, payment 1.1 s (three attempts), inventory 180 ms, DB 70 ms, local remainder 100 ms. Identify likely contributors and three evidence checks before changing timeouts.

**Check:** Notice that retries amplify work; verify provider latency, attempt timing, timeout policy, and whether branches overlap. Do not simply add more retries.

### Exercise C — Design metric labels

Choose labels for request count and latency metrics. Candidate values: service, environment, region, route, status, user ID, order ID, full URL, trace ID.

**Suggested answer:** bounded service/environment/region/route-template/status can be appropriate. User/order/trace IDs and arbitrary full URLs should not be metric labels.

### Exercise D — Sampling plan

Design a trace policy for a low-traffic payment service and a high-volume catalog service. State what you retain, where the decision occurs, what happens if the tail-sampler is overloaded, and which metrics stay unsampled.

**Check:** Explain rare-error retention, baseline representativeness, capacity, coherence, and fallback/drop policy.

### Exercise E — Failure game day

Assume the telemetry backend is unreachable for 20 minutes during peak traffic. Predict application, agent, collector, and dashboard behavior. Set queue bounds, timeouts, retry/backoff, drop priority, and recovery behavior. Decide how operators know data was lost.

### Exercise F — Privacy review

Review a proposed span attribute list containing `user.email`, `authorization`, `order_id`, `http.route`, `db.statement`, and `payment.card_last4`. Mark each retain, transform, redact, or reject, and justify using business need, sensitivity, cardinality, and access control.

### Exercise G — Implement end-to-end propagation

Instrument one HTTP server and one downstream client with OpenTelemetry in a language of your choice. Then pass context through a queue consumer. Verify trace parentage/links, stable names, duration, error status, and that disabling the backend does not block the request. Use official language SDK docs for the specific API.

### Exercise H — Write a useful alert

Define a checkout availability or latency SLI, choose an SLO window/target, identify the event denominator, propose a fast-burn page and a slower ticket, and explain what traces/logs provide during response.

## 16. Final mock interview

> ⏱️ **Set a 45-minute timer.** Think aloud, ask clarifying questions, draw as you explain, and leave the last few minutes for trade-offs and validation.

### The scenario

You own observability for a global food-delivery platform. A customer request enters through an API gateway, fans out to restaurant search and pricing, then creates an order using payment and courier allocation. Order updates flow through Kafka to customer notifications. Traffic has daily peaks, partner APIs are unreliable, and the platform operates in three regions. A new deployment caused some users to see “order pending” for several minutes while aggregate service health looked normal.

Design the telemetry architecture and explain how you would detect, diagnose, and prevent recurrence. State assumptions and lead the discussion as if speaking to a senior interviewer.

### Interviewer follow-ups

1. How do you propagate context through fan-out and Kafka?
2. What do you do when several messages from different traces are processed in one batch?
3. How can aggregate metrics look normal while users are stuck pending?
4. How do you capture rare partner timeouts without retaining every trace?
5. How do retries change both latency and dependency load?
6. How do you alert without paging on every partner error?
7. What if the trace collector is unavailable during the incident?
8. Which attributes might expose personal or payment data?
9. How would you distinguish a rollout regression from regional dependency failure?
10. How do you prove that the fix improved user outcomes?

### Strong response structure

1. Clarify the pending-state user impact, relevant SLIs, traffic shape, data sensitivity, and operational constraints.
2. Draw the request and event paths. Identify span boundaries, propagation, retries, and asynchronous links.
3. Define the metrics and SLOs that detect stuck orders and latency, including queue age and state-transition lag.
4. Describe SDK/collector/backend architecture, sampling, cardinality controls, regional resilience, access, and retention.
5. Walk through incident diagnosis: compare rollout cohorts/regions, inspect state-transition and queue-age metrics, then representative traces and logs.
6. Explain failure isolation and telemetry loss behavior.
7. State trade-offs and how you would validate overhead, completeness, and cost.
8. Close with prevention: deployment comparison, contract/propagation checks, alert ownership, and a post-incident test.

### Evaluation rubric (0–2 each)

| Area | 0 | 1 | 2 |
|---|---|---|---|
| Problem framing | Jumps into vendors | Some requirements | Defines user impact and constraints |
| Trace model | IDs only | Basic spans | Correct sync/async causality, retries, links |
| Signals and SLOs | Tool-centric | Some metrics | User-facing SLI plus diagnostic signals |
| Cost and scale | Ignored | Mentions sampling | Sizes/bounds pipeline and cardinality |
| Resilience | Telemetry assumed healthy | Some retries | Explicit bounded, non-blocking failure design |
| Security/privacy | Ignored | Generic security | Concrete minimization, access, retention controls |
| Diagnosis | Guesses cause | Uses traces | Evidence-based, scoped comparisons and mitigation |
| Communication | Unstructured | Understandable | Clear assumptions, trade-offs, decision summary |

Target: **13/16 or higher**, with no zero in trace model, resilience, or SLOs. Repeat the mock after completing the exercises and compare explanations, not just score.

## 17. Progressive mastery checklist

> 🏁 Tick a level only when you can explain it without reading the notes. If a box feels shaky, return to that section and teach it back in your own words.

### Level 0 — Beginner

- [ ] Explain observability in your own words.
- [ ] Give one diagnostic question best answered by metrics, logs, and traces.
- [ ] Explain why one user request may span many services.

### Level 1 — Foundations

- [ ] Define trace, span, context, parent, event, attribute, and status.
- [ ] Draw and narrate a trace across gateway, service, DB, and dependency.
- [ ] Explain why parent duration may exceed or differ from child durations.

### Level 2 — Engineering

- [ ] Explain extraction/injection and how context crosses HTTP/RPC and queues.
- [ ] Distinguish OTel API, SDK, instrumentation, OTLP, Collector, and backend.
- [ ] Pick auto vs manual instrumentation for a concrete service.
- [ ] Explain span links for batch/multi-cause async work.

### Level 3 — Production

- [ ] Choose a sampling policy and explain its blind spots.
- [ ] Identify high-cardinality fields and propose bounded alternatives.
- [ ] Design non-blocking export with bounded memory and failure behavior.
- [ ] Explain privacy controls for logs, traces, and metrics.
- [ ] Use SLI/SLO/error budget language correctly and design actionable alerting.

### Level 4 — Senior design

- [ ] Design an observability pipeline for multi-region high traffic.
- [ ] Describe capacity, cost, retention, tenancy, and collector failure domains.
- [ ] Diagnose a p99 regression using metrics, traces, logs, deployments, and saturation data.
- [ ] Explain how retries, queues, partial sampling, and missing instrumentation distort evidence.
- [ ] Defend at least two alternative designs and their trade-offs.

### Level 5 — Interview ready

- [ ] Lead the final mock interview in 45 minutes with clear assumptions.
- [ ] Answer all follow-ups without treating a vendor as the design.
- [ ] Connect observability to resilience, messaging, security, and SLOs.
- [ ] Give a rollout and validation plan, including overhead and failure tests.
- [ ] Explain what the system cannot observe and how responders should handle that uncertainty.

## 18. One-page revision sheet

| Remember | In one line |
|---|---|
| **Trace / span** | One operation’s causal journey / one timed step in that journey. |
| **Context** | The thread that connects spans across services and messages. |
| **Metrics / logs / traces** | Population / event / selected causal path. |
| **OpenTelemetry** | Vendor-neutral tools and conventions for telemetry; not the backend. |
| **Head / tail sampling** | Decide early and cheaply / decide with more context and more buffering. |
| **Cardinality** | Keep metric labels bounded; never label by raw user, order, or trace IDs. |
| **Privacy** | Minimize first, redact, restrict access, encrypt, and retain intentionally. |
| **Failure behavior** | Bounded, non-blocking export keeps telemetry trouble away from checkout. |
| **SLOs** | Metrics measure user outcomes; sampled traces help explain them. |
| **Incident loop** | Scope → inspect changes and SLI → compare traces → check dependencies → mitigate → verify. |

## 19. Glossary

- **Attribute** — key/value metadata attached to telemetry.
- **Baggage** — propagated key/value data carried with trace context; use sparingly because it crosses service boundaries and can add privacy/cost risk.
- **Collector** — service or agent that receives and processes telemetry.
- **Context propagation** — carrying causal metadata across process/protocol boundaries.
- **Exemplar** — link from an aggregate metric observation to a representative trace.
- **Instrumentation** — code or agents that produce telemetry.
- **OTLP** — OpenTelemetry Protocol.
- **Sampling** — selecting telemetry for retention.
- **Span link** — causal association that does not claim a single parent.
- **Telemetry** — emitted operational data.
- **Trace context** — identifiers and flags used to correlate spans.

### Baggage in practice

Baggage is not the same as span attributes: baggage is propagated to downstream services, while span attributes describe a recorded span. Propagation can expose values to more components than expected and grow headers. Use a strict allowlist of small, non-sensitive values; avoid user identities and secrets; cap size; and do not rely on baggage for authorization or trusted policy.

---

### 🔁 A simple study loop

**First pass:** Levels 0–2.  
**Second pass:** draw the platform and complete Exercises A–D.  
**Third pass:** study failure, security, and SLOs; complete Exercises E–H.  
**Final pass:** take the mock interview aloud, then update the mastery checklist.

The goal is clear reasoning and defensible choices—not memorizing the notes word for word.
