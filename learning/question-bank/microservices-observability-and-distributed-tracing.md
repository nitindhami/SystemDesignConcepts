# Question Bank: Microservices Observability & Distributed Tracing

Try each question before reading the model answer. For design questions, clarify constraints first and draw the data flow.

## L0 — Beginner

### OBS-001 · [L0] [concept] What does observability mean in a distributed application?

**Model answer:** The ability to infer what the system is doing from emitted evidence such as metrics, logs, and traces. It helps operators investigate behavior they did not anticipate. Telemetry can be incomplete, delayed, sampled, or dropped, so it is evidence rather than perfect truth.

**Follow-up:** Why is “all services are up” insufficient to prove a checkout works?

### OBS-002 · [L0] [concept] Explain the difference between metrics, logs, and traces.

**Model answer:** Metrics summarize numeric behavior over a population and time, logs record events, and traces show the timed causal path of a selected operation across components. Use metrics to detect and quantify, traces to localize, and logs to inspect event details.

### OBS-003 · [L0] [concept] What are a trace and a span?

**Model answer:** A trace represents work for one logical operation. A span is one timed operation within that work, with identifiers, relationships, timing, name, attributes, events, and outcome.

## L1 — Foundations

### OBS-004 · [L1] [concept] How does trace context connect spans across services?

**Model answer:** A caller injects trace context into request metadata; the receiver extracts it and creates a related span. The current span context is injected into outgoing calls. This must also survive gateways and execution-context boundaries. Context is for correlation, never authorization.

### OBS-005 · [L1] [concept] What information belongs on a span?

**Model answer:** A stable operation name, trace/span identifiers and parent or links, start and duration, kind, bounded diagnostic attributes, events, and outcome/status. Do not add secrets or unbounded identifiers by default.

### OBS-006 · [L1] [debugging] A request trace has a long parent span but short child spans. What could explain the difference?

**Model answer:** Local processing, uninstrumented work, waiting between child operations, queueing, children that overlap, or missing spans. Parent duration is not expected to equal the sum of child durations.

## L2 — Engineering

### OBS-007 · [L2] [concept] What does OpenTelemetry provide, and what does it not provide?

**Model answer:** OTel provides vendor-neutral APIs, SDKs, instrumentation, protocol conventions, and semantic conventions for generating, processing, and exporting telemetry. It is not a storage backend or dashboard by itself. OTLP is a transport protocol; a Collector can receive and process telemetry before export.

### OBS-008 · [L2] [design] How would you instrument an HTTP service and its database calls?

**Model answer:** Use supported framework/client instrumentation for inbound and outbound boundaries, establish stable route-template names, propagate context, and add manual spans only around meaningful domain work. Record duration and outcome with bounded attributes. Avoid duplicating auto-created spans and avoid capturing request bodies or secrets.

### OBS-009 · [L2] [design] How do you trace asynchronous Kafka processing?

**Model answer:** Inject context into message headers at publish and extract at consume. Create producer and consumer/process spans, record bounded topic/group/outcome/attempt data, and represent multiple causes or batch work with span links where appropriate. Keep business IDs separate from trace IDs and trace retries/dead-letter handling.

### OBS-010 · [L2] [trade-off] When is a span link preferable to a parent-child relationship?

**Model answer:** When work has multiple causal inputs, such as a batch containing messages from multiple traces, or when a long-lived async task should be associated with producer context without pretending it is a synchronous child. Links preserve causality without claiming a single parent.

## L3 — Production

### OBS-011 · [L3] [trade-off] Compare head and tail sampling.

**Model answer:** Head sampling decides early, is cheap, and creates a coherent decision but cannot select based on eventual outcome. Tail sampling can retain errors or slow traces after inspecting them, but requires buffering, trace-aware routing, and capacity planning. Population-level SLO metrics should not depend on sampled traces.

### OBS-012 · [L3] [concept] Why is high metric cardinality dangerous?

**Model answer:** Each distinct label combination can create another series and index entry, increasing memory, storage, query latency, and cost. Unique user IDs, order IDs, URLs, or trace IDs are usually unsuitable metric labels. Use bounded dimensions such as route templates and status classes.

### OBS-013 · [L3] [design] How do you keep telemetry failure from affecting checkout?

**Model answer:** Export asynchronously with bounded buffers, strict timeouts, capped retries with jitter, and a deliberate drop policy. Prioritize important telemetry, expose collector/drop health where feasible, and test backend outages at peak load. Never make a remote telemetry backend part of the purchase success path.

### OBS-014 · [L3] [security] What sensitive information can telemetry expose, and what controls do you apply?

**Model answer:** Headers, bodies, URLs, SQL, stack traces, identifiers, and payment/customer details can leak. Minimize at source, use allowlists and templates, redact centrally as defense in depth, restrict and audit access, encrypt, and define retention/deletion. Do not rely on hiding fields in dashboards.

### OBS-015 · [L3] [concept] How do SLI, SLO, SLA, and error budget relate?

**Model answer:** An SLI is a measured user outcome, an SLO is its target over a window, an SLA is an external commitment with possible consequences, and the error budget is the unreliability tolerated by the SLO. Metrics measure the population; traces and logs help explain violations.

### OBS-016 · [L3] [debugging] Checkout p99 doubles, while CPU is normal. What do you investigate?

**Model answer:** Scope by route, region, and cohort; inspect SLI trends and recent changes; compare slow and healthy traces; determine whether time is dependency wait, retries, queueing, DB pool wait, or uninstrumented local work; inspect dependency saturation and logs; mitigate and confirm recovery via the user-facing SLI.

## L4 — Advanced

### OBS-017 · [L4] [trade-off] A sampled trace is missing. Can you conclude the request never happened?

**Model answer:** No. It may have been unsampled, lost in propagation/export/collector failure, filtered, or expired. Use request/business metrics and durable system-of-record data to establish population truth; check sampling and dropped telemetry signals.

### OBS-018 · [L4] [design] How would you retain rare errors without storing every trace?

**Model answer:** Keep a baseline representative sample and apply tail-sampling policies for errors/slow critical flows. Route spans by trace ID to the same sampler, size the decision buffer at peak traffic, and define overflow/fallback behavior. Measure sample/drop rates and keep SLO metrics independent.

### OBS-019 · [L4] [security] An API gateway accepts external trace headers. What can go wrong?

**Model answer:** Malformed or oversized context, forced sampling that increases cost, misleading parentage, and propagation of untrusted metadata. Validate inputs, cap size, apply local policy at trust boundaries, and never treat context as identity or authorization.

### OBS-020 · [L4] [debugging] Trace duration differs from the latency metric. Give plausible reasons.

**Model answer:** The measurements use different boundaries or populations; traces are sampled/incomplete; clock skew affects timestamps; async work is included in one but not the other; retries are counted differently; or instrumentation is missing. Align definitions and treat traces as diagnostic samples.

## L5 — Senior interview

### OBS-021 · [L5] [design] Design observability for 400 services at 100k requests/second peak across three regions.

**Model answer outline:** Clarify critical journeys, SLIs, data policy, retention, and loss tolerance. Standardize OTel instrumentation and propagation; use local collectors plus regional gateways; separate metrics/traces/logs; use bounded labels, sampling, retention tiers, and capacity estimates; design access controls and failure isolation; test peak load and backend outages. Explain tail-sampling routing and overflow behavior.

### OBS-022 · [L5] [debugging] Users see orders stuck in “pending,” but aggregate service health is green. What signals would reveal this?

**Model answer:** Define a user outcome such as time from order acceptance to terminal state. Track state-transition lag, queue age/consumer lag, event processing failures, pending-order age distribution, and cohort/region/deployment breakdowns. Trace request-to-event context and inspect consumer retries/DLQ plus logs. Health checks alone do not capture workflow completion.

### OBS-023 · [L5] [trade-off] Would you use sampled traces to calculate checkout availability SLO?

**Model answer:** Usually no. Sampling can bias the denominator and rare outcomes. Use a reliable unsampled aggregate metric or event stream with an explicit eligibility and outcome definition; use traces to diagnose examples and correlate with exemplars.

### OBS-024 · [L5] [design] Explain control plane versus data plane in an observability architecture.

**Model answer:** Business requests and messages are data-plane work. Instrumentation configuration, collectors, sampling/routing policy, telemetry backends, dashboards, and alert evaluation form the observability/control plane. Failure isolation matters, but the planes can share resources, so export must be bounded and non-blocking.

### OBS-025 · [L5] [design] How would you validate a new instrumentation rollout?

**Model answer:** Pilot a critical path; verify trace propagation across sync and async boundaries, semantic consistency, error/status behavior, and privacy; compare spans with request metrics; measure CPU, memory, network, latency, cardinality, and cost; test backend outage and traffic spikes; then expand gradually with rollback and ownership.

## Revision map

| If you struggled with… | Revisit |
|---|---|
| OBS-001–006 | Topic notes: fundamentals and trace context |
| OBS-007–010 | Topic notes: OpenTelemetry and async propagation |
| OBS-011–016 | Topic notes: sampling, cardinality, SLOs, production |
| OBS-017–020 | Topic notes: limitations, trust boundaries, diagnosis |
| OBS-021–025 | Topic notes: platform design and final mock interview |
