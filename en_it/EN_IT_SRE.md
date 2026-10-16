# IT Terminology: SRE & Incident Response

### 12. What is MTTR (Mean Time To Recovery)?

> One-line answer: **The average time from failure to recovery — the lower the better for resilience. It is the sum of detection (MTTD) and repair time, shortened by automated detection, rollback, and runbooks.**

**MTTR (Mean Time To Recovery)** is the average time it takes from the moment a failure occurs until normal service is restored. The acronym stands for Mean Time To Recovery, or sometimes Mean Time To Repair, and it is one of the core metrics that directly determines service availability. It is measured as the average of (recovery completion time − failure start time) across the N failures that occurred during a given period. For example, if four failures occurred in one month with recovery times of 30 minutes, 60 minutes, 15 minutes, and 45 minutes respectively, the MTTR is 37.5 minutes.

Reducing MTTR is usually a more practical lever for improving availability than increasing MTBF. You cannot prevent every failure in advance, but you can recover quickly from the failures that do occur.

#### Improving MTTR

- **Automated health checks and automatic rollback**: When an anomaly is detected immediately after deployment, automatically revert to the previous version.
- **Pre-written Runbooks**: Prepare step-by-step procedures for common failure scenarios in advance.
- **Sufficient on-call staffing and escalation paths**: Distribute the load so the burden does not fall on a single person.
- **Pre-automation of frequent failure scenarios**: Runbook → Runbook Automation → Self-healing.

#### MTTD (Mean Time To Detect)

This is the average time from when a failure actually occurs until an operator becomes aware of it. It is a component of MTTR and is measured as the average of (alert time − actual failure start time). Reducing MTTD is the first step toward shortening MTTR.

- **Refining monitoring alert rules**: Reduce both false positives (spurious alerts) and false negatives (missed alerts).
- **Synthetic Monitoring**: Proactively check real user scenarios.
- **Customer-Impact Metric alerts first**: Prioritize over simple resource alerts.
- **Strengthening Observability**: Cross-reference Logs / Metrics / Traces.

#### MTBF (Mean Time Between Failures)

This is the average time from the end of one failure until the next failure occurs. It is a measure of system reliability and is calculated as (total uptime − total downtime) / number of failures.

- **Recurrence prevention based on Root Cause Analysis (RCA)**: Systematically block the repetition of the same failure.
- **Automatic blocking of failure-inducing patterns**: For example, automatically halt deployment when health checks fail.
- **Chaos engineering**: Discover and remediate weaknesses in advance.

#### Calculating Availability

Availability = MTBF / (MTBF + MTTR)

| Availability | Annual Downtime | Monthly Downtime |
|---|---|---|
| 99% (2-nine) | ~3.65 days | ~7.2 hours |
| 99.9% (3-nine) | ~8.77 hours | ~43.2 minutes |
| 99.95% | ~4.38 hours | ~21.6 minutes |
| 99.99% (4-nine) | ~52.6 minutes | ~4.32 minutes |
| 99.999% (5-nine) | ~5.26 minutes | ~25.9 seconds |

---

### 13. What is a Postmortem?

> One-line answer: **A document/process that captures a failure's cause, timeline, impact, and prevention measures after it is resolved — focused on system improvement, without blaming individuals (Blameless).**

A **Postmortem** is both a document and a process for summarizing what happened, why it happened, and how to prevent it from happening again after a failure has been resolved. The term derives from the Latin "post mortem" (after death) and is a core asset of SRE culture. It is not merely about writing an incident report; it is the activity of accumulating organizational learning so that the same kind of failure does not recur.

A good postmortem does not blame people (Blameless), seeks the root cause rather than surface symptoms (RCA), and concludes with clear action items. When a postmortem becomes a mere report, the same failure repeats; when it is accumulated as a systemic asset, the reliability curve trends upward.

#### Postmortem Components

| Section | Content |
|---|---|
| **Timeline** | The chronological flow of the incident (detection → diagnosis → mitigation → recovery). Recorded at minute granularity in UTC or a single reference time zone. |
| **Impact** | Number of affected users, downtime, and business loss (revenue, SLA violations, etc.). |
| **Root Cause** | The actual cause, not the surface-level trigger. |
| **Trigger** | The change or event that superficially set off the incident. |
| **Detection** | How it was discovered, and whether it could have been detected sooner. |
| **Response** | What was done and whether it was effective, and what was inefficient. |
| **Action Items** | Follow-up tasks with assigned owners and due dates for preventing recurrence. |
| **What went well / What we learned** | Patterns to reinforce and newly discovered facts. |

#### RCA (Root Cause Analysis)

An analysis technique for finding the root cause rather than the surface symptom. Representative techniques:

- **5 Whys**: Ask "Why?" five times to trace down to the root.
  - Example: Service is down → Why? DB connection failed → Why? Connection pool exhausted → Why? A query held a lock → Why? An index-less full scan → Why? An index was missed when a new column was added.
- **Fishbone Diagram (Ishikawa Diagram)**: Visualize causes by category (people, process, technology, environment).
- **Fault Tree Analysis**: Decompose the failure into a tree structure (expressing causality with AND/OR gates).

#### Blameless Postmortem

A culture that looks for flaws in the system rather than individual mistakes, and a core principle of the Google SRE Book.

- **Premise**: "People make mistakes — the system must absorb those mistakes."
- **Effect**: Encourages honest reporting, leads recurrence-prevention actions toward systemic improvements, and establishes a culture of trust.
- **Anti-pattern**: Interrogating "who was at fault" → omitted reports → repetition of the same failure.

---

### 14. What are SLO / SLI / SLA?

> One-line answer: **SLI is the measured indicator (availability, latency), SLO is the target (e.g. 99.9%), and SLA is the contract with customers (with penalties on breach). The gap between the SLO and reality is the Error Budget.**

**SLO / SLI / SLA** are three-tiered concepts for quantitatively defining, measuring, and committing to service quality. The SLI is the current measured value, the SLO is the internal target, and the SLA is the external contract. They are typically designed with a safety-margin structure of SLA (external commitment) < SLO (internal target) < SLI (actual measured value).

#### SLI (Service Level Indicator)

A value that quantitatively measures service quality. It answers the question, "What level is our service at right now?"

- **Common SLIs**: Availability, Latency (p50/p95/p99), Throughput, Error Rate, Data Freshness.
- **Example**: "Over the past hour, 99.95% of HTTP requests responded within 500ms."

#### SLO (Service Level Objective)

A target value for an SLI — an internal commitment to "achieve at least this much." The **time window** is key — it is only meaningful when the measurement period is specified, such as "99.9% over a 30-day rolling window."

- **Example**: "99.9% monthly availability," "p99 latency < 200ms," "error rate < 0.1%."

#### SLA (Service Level Agreement)

The contractualization of an SLO made with customers or external parties. A violation is accompanied by a penalty (such as service credits). The SLA target is usually set lower than the internal SLO (a safety margin).

- **Example**: Internal SLO 99.9% → external SLA 99.5%.
- The SLAs of cloud providers such as AWS and GCP are usually 99.9% to 99.99%.

#### Error Budget

The slack remaining from 100% − SLO, representing "allowed downtime." A 99.9% SLO → 0.1% downtime → about 43.2 minutes allowed over a 30-day basis. The principles emphasized by Google SRE are:

- If the Error Budget remains → deploying new features is OK, and risky changes are allowed.
- If the Error Budget is fully spent → focus solely on stability work (testing, automation, paying down technical debt).
- **Effect**: Balance development velocity and stability through data-driven decision-making.

#### Matrix Example

| Metric | SLI (current measurement) | SLO (internal target) | SLA (external contract) |
|---|---|---|---|
| Availability | 99.95% | 99.9% | 99.5% (credits on violation) |
| Latency | p99 = 180ms | p99 < 200ms | p99 < 500ms |
| Error Rate | 0.03% | < 0.1% | < 1% |

---

### 15. What is a SPOF (Single Point of Failure)?

> One-line answer: **A single point whose failure halts the entire system — eliminated through redundancy, replication, and automatic failover. It covers both physical and human SPOFs.**

A **SPOF (Single Point of Failure)** is a component whose failure brings down the entire system. It is the greatest enemy of availability and the first thing an SRE checks for. SPOFs typically arise not only in physical components but also in human resources (a system that only one person knows).

#### Physical SPOFs

- A single DB master (read replicas alone are not enough — the write path is a SPOF).
- A single load balancer.
- A single authentication server / SSO system.
- A single network switch / internet line.
- A single AZ / region.

#### Eliminating SPOFs

- **Redundancy (Active-Standby)**: Normally only one node is used; on failure, traffic automatically switches over.
- **Clustering (Active-Active)**: Multiple nodes handle traffic simultaneously, so if one dies the others immediately absorb the load.
- **Automatic failover**: Switches to a backup without human intervention.
- **Multi-AZ / multi-region**: Distributes failures at the data-center and regional level.

#### Human SPOFs

A system or operational procedure that only one person knows is also a SPOF. When that person is on vacation, leaves the company, or is on sick leave, system operations grind to a halt.

- **Remedies**: Documentation + knowledge sharing (brown-bag sessions) + pair on-call (two people learning to respond together) + handoff simulation before vacations.

#### Runbook

A step-by-step procedure for a specific operational task or incident response. It is the most direct remedy for SPOFs (especially human SPOFs).

- **Composition**: Preconditions, step-by-step commands (at a copy-paste level), verification procedures, rollback procedures, and escalation paths.
- **Effect**: Reduces the cognitive burden on on-call staff, enables fast onboarding of newcomers, and brings consistency to night and weekend responses.
- **Evolution stages**:
  1. Manual Runbook (a person reads it and copy-pastes commands).
  2. Semi-automated Runbook (each step is scripted, triggered by a person).
  3. Runbook Automation (runs automatically when conditions are met).
  4. Self-healing System (recovers itself without a person).

#### Toil

Manual operational work that could be automated. Google SRE recommends keeping Toil within 50% of operational time.

- **Characteristics of Toil**: Manual, repetitive, automatable, tactical, no enduring value, and grows in proportion to service growth.
- **Reduction methods**: Runbook → automation, removing alert noise, and providing self-service tools.

---

### 16. What is Observability?

> One-line answer: **The ability to infer a system's internal state from the outside via the three pillars — logs, metrics, and traces — so you can ask questions and find the root cause even of unforeseen failures.**

**Observability** is the ability to infer the internal state of a system from its externally observable outputs. It differs from simple Monitoring.

- **Monitoring**: Watches for defined problems (known unknowns) — observes only the metrics for which alerts were configured in advance.
- **Observability**: Diagnoses even undefined problems (unknown unknowns) — lets you ask arbitrary questions after the fact.

In distributed systems (especially microservice architectures), simple monitoring alone has limits, which is why Observability has become essential. Good Observability is when you can cross-reference the three data types — Logs / Metrics / Traces — and estimate the root cause within five minutes.

#### Three Pillars of Observability

##### Logs

Chronological records of events.

- **Types**: Structured logs (Structured Log, JSON — easy for machines to parse) and unstructured logs (free-form text — easy for humans to read but hard to aggregate).
- **Tools**: Elasticsearch / OpenSearch / Loki / Splunk, with collectors such as Fluent Bit, Fluentd, and Filebeat.
- **Stacks**: ELK Stack (Elasticsearch + Logstash + Kibana), EFK Stack (Fluentd/Fluent Bit instead of Logstash), PLG Stack (Promtail + Loki + Grafana).
- **Strengths**: Detailed context, advantageous for debugging.
- **Weaknesses**: High storage cost, limited real-time aggregation.

##### Metrics

Numerical indicators over time.

- **Types**:
  - **Counter**: A value that only increases (request count, error count).
  - **Gauge**: A value that can fluctuate arbitrarily (CPU utilization, queue length).
  - **Histogram**: A distribution (p50 / p95 / p99 of response times).
  - **Summary**: Similar to Histogram but calculated on the client side.
- **Tools**: Prometheus (the de facto standard), Thanos (long-term retention), VictoriaMetrics, Datadog, New Relic.
- **Strengths**: Fast aggregation, easy to write alert rules, time-series visualization.
- **Weaknesses**: Risk of cardinality explosion (too many label combinations cause memory/storage to balloon).

##### Traces

Tracing the path a request takes as it passes through multiple services.

- **Concepts**:
  - **Trace**: The entire journey of a single user request.
  - **Span**: A unit of work within a Trace (one service call, one DB query, etc.).
  - **Trace Context (W3C)**: The standard for propagating the trace ID between services.
- **Tools**: Jaeger, Tempo, Zipkin, AWS X-Ray, Datadog APM.
- **Strengths**: Visualizes the call flow between microservices and pinpoints exactly where bottlenecks occur.
- **Weaknesses**: Storing every request causes costs to explode → sampling is needed (usually 1% to 10%).

#### OpenTelemetry (OTel)

A CNCF standard that unifies the collection of the three data types above (Logs/Metrics/Traces).

- **Purpose**: Avoid vendor lock-in — once you collect with OTel anywhere, you can freely swap out the backend.
- **Composition**:
  - SDK: Embedded in application code to generate data.
  - Collector: Collects → processes → forwards to the backend (filtering / sampling / transformation).
  - Auto-instrumentation: Automatic instrumentation without code modification.

---

<br/>

## Reference

- [Google SRE Book (free)](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [OpenTelemetry Official Docs](https://opentelemetry.io/docs/)
- [Atlassian Incident Management Handbook](https://www.atlassian.com/incident-management)
- [← Back to EN_IT_Terminology](EN_IT_Terminology)
