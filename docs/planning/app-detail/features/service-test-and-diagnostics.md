| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Service Test And Diagnostics Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `service-test-and-diagnostics`

## Feature Intent

Service Test And Diagnostics owns diagnostic request and result lifecycle for activation handoff, repair isolation, customer self-care, SLA validation, post-change validation, restoration proof, CPE checks, line tests, throughput tests, reachability checks, synthetic tests, and network-domain diagnostics.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Diagnostic request | NOC analyst | Test is requested with valid service/resource context, purpose, priority, parameters, and execution authority. |
| Diagnostic result | Service assurance engineer | Result is interpreted as pass, fail, inconclusive, blocked, or unsafe with evidence and next action. |
| Test catalog entry | Network domain SME | Test type, parameters, safety rules, timeout, and supported technologies are approved. |
| Customer self-care test exposure | Service desk or care owner | Customer-facing diagnostics expose safe status and avoid restricted network details. |
| SLA validation test | SLA manager | Test result is suitable for service-quality, breach, credit, or enterprise review evidence. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Run targeted diagnostics from incident, ticket, or alarm triage. | Fault isolation proceeds with evidence instead of guesswork. |
| Service assurance engineer | Compare tests across service, resource, CPE, path, and synthetic layers. | Root-cause and restoration decisions are supported by repeatable diagnostics. |
| Service desk or care agent | Initiate permitted diagnostics during customer contact. | Care can explain test status without privileged network access. |
| Field dispatcher | Attach diagnostics to a repair work order. | Field crew receives fault isolation evidence and post-repair validation requirement. |
| SRE or automation engineer | Execute safe diagnostics inside runbooks. | Automation uses approved test catalog entries, idempotency, and rollback constraints. |

## Core Scenarios

- A post-activation handoff fails service test; diagnostics link to service order, activation evidence, inventory resource, and fulfillment fallout.
- A customer self-care line test detects CPE unreachable and creates a trouble ticket with test evidence.
- A NOC analyst runs path diagnostics during an incident and identifies an upstream transport fault.
- A post-change validation test fails, blocking change closure and creating incident or rollback recommendation.
- Restoration cannot be confirmed by alarm clear alone; service tests validate throughput, reachability, and customer service health before incident closure.

## Workflow

1. **Trigger:** Incident, ticket, service problem, activation handoff, change validation, SLA review, self-care session, automation runbook, or NOC analyst requests a diagnostic.
2. **Validation:** Diagnostics validates requester role, service/resource state, test catalog support, customer consent or purpose, safety constraints, maintenance/change context, and duplicate active tests.
3. **Execution:** Diagnostics orchestrates the request to test engines, probes, controllers, CPE platforms, activation systems, or synthetic monitoring with correlation ID and timeout.
4. **Interpretation:** Diagnostic result is normalized with pass/fail/inconclusive/blocked state, confidence, measurements, thresholds, topology references, and recommended next action.
5. **Handoff:** Results update incident, ticket, service problem, SLA evidence, activation fallout, change validation, field dispatch, automation runbook, or care guidance.
6. **Exception:** Unsafe test, unreachable test engine, stale service inventory, timeout, partial result, or customer privacy restriction creates a diagnostic exception queue.

## Acceptance Criteria

1. Given a NOC analyst requests a service test from an incident, when service and resource references are valid, then a TMF653 diagnostic request is created with purpose, test type, parameters, priority, owner, and incident reference.
2. Given a diagnostic engine returns measurements, when the result is received, then Diagnostics stores normalized status, metrics, thresholds, evidence link, source reference, and recommended next action.
3. Given a test type is unsafe during an active maintenance window or emergency change, when the request is submitted, then Diagnostics blocks or requires approved override with risk evidence.
4. Given a self-care diagnostic fails, when a trouble ticket is created, then the ticket includes the permitted diagnostic result and excludes restricted topology or raw probe data.
5. Given a test engine times out, when retry policy allows retry, then Diagnostics records retry count, timeout reason, operator visibility, and eventual pass/fail/inconclusive state.
6. Given restoration validation requires multiple tests, when all required tests pass, then the incident or change receives restoration evidence with test result IDs and timestamps.
7. Given service inventory is stale, when a diagnostic cannot map target resources, then Diagnostics opens a data quality task and prevents automated remediation based solely on the inconclusive result.
8. Given SLA validation uses diagnostic evidence, when test results are exported, then SLA manager receives measurement, timestamp, service reference, threshold, and evidence retention class.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Diagnostic could disrupt customer service | Enforce test safety policy, approval, maintenance context, and rollback or abort controls. |
| Multiple channels request same test | Deduplicate compatible requests, preserve each source reference, and publish result to authorized consumers. |
| Partial path result | Mark result as partial, show missing segment, and avoid definitive restoration or SLA claims. |
| Test engine unavailable | Queue, retry, fail fast, or route to manual SME according to diagnostic purpose and urgency. |
| Customer privacy restriction | Mask customer location, CPE identifiers, and payload samples based on role and purpose. |
| Partner/offnet diagnostic | Store partner ticket/test reference and permitted result without mastering partner network state. |

## Suite Gap Review Closure Addendum

Source review: [04 Oss Operations Assurance Gap Review](../../../../suite-gap-reviews/04-oss-operations-assurance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Medium | Diagnostic safety and live-service guardrails. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given alarms are correlated to impacted services/customers, when inventory/topology confidence is stale or conflicting, then impact is marked uncertain with correction route and communication constraints.
2. Given a major incident is declared, when customer, enterprise, regulatory, care, self-care, and executive communication audiences are identified, then each audience receives approved status, restoration ETA, and evidence with masking rules.
3. Given restoration is claimed, when diagnostics, alarm clearance, customer impact, and performance evidence do not agree, then incident closure is blocked and RCA remains open.

### Negative Scenario Additions

1. Topology confidence is low and outage notice would name unaffected customers; hold proactive communication until impact is corrected or approved as uncertain.
2. Suppression remains active after maintenance ends; alert NOC and prevent false restoration closure.
3. RCA identifies recurring vendor defect but no problem/known-error backlog is created; block RCA closure.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

Related TMF APIs: [TMF653 Service Test Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF638 Service Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639 Resource Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF641 Service Order](../../../../../references/tmforum-open-apis/openapi-specs/TMF641_ServiceOrder), [TMF640 Activation Configuration](../../../../../references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration).

- TMF653 covers service test create, query, update, lifecycle, test measure, related service/resource, and notification behavior.
- Diagnostic events must include `serviceTestRequested`, `serviceTestStarted`, `serviceTestCompleted`, `serviceTestFailed`, `serviceTestTimedOut`, `serviceTestBlocked`, and `serviceTestEvidenceLinked`.
- Extension API is required for diagnostic catalog safety policy, raw measurement evidence pointer, multi-engine orchestration, customer-safe result projection, and test-engine health because TMF653 does not define these controls.
- Data must store test purpose, source channel, requester, test type, target service/resource, parameters, safety rule, source engine, result metrics, thresholds, status, confidence, and evidence references.

## Integrations And Handoffs

- Activation and fulfillment provide service order and activation evidence for pre/post-activation testing while Diagnostics owns diagnostic request/result records.
- Inventory And Topology provides service/resource targets and topology confidence for test planning.
- NMS/EMS, probes, controllers, CPE platforms, cloud observability, and synthetic monitoring execute tests through adapters.
- Incident, trouble ticket, service problem, change, field, SLA, self-care, partner, and care apps consume diagnostic results through APIs/events and governed projections.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Diagnostic execution must support high-priority incident tests, scheduled SLA tests, self-care bursts, and post-change validation without starving critical repair tests.
- Test orchestration must expose timeout, retry, queue, engine latency, and partial-result state.
- Diagnostic result storage must handle measurement volume, attachment evidence, retention class, and replayable event publication.
- Diagnostic UI and customer-safe projections must be accessible, localized, and role-aware.

## Security, Privacy, And Compliance

- Diagnostics must enforce privileged test execution, customer consent or permitted purpose, data masking, tenant isolation, attachment scanning, retention, and legal hold.
- Tests that could modify service state, collect payload samples, expose CPE details, or interact with lawful intercept-sensitive resources require explicit policy control.
- SLA and regulatory exports must include test method, timestamp, threshold, service reference, and evidence integrity metadata.

## Observability And Operations

- Dashboards must show test request volume, engine health, queue age, timeout rate, pass/fail/inconclusive mix, unsafe-block count, self-care diagnostic volume, and restoration validation coverage.
- Alerts must detect test-engine outage, excessive timeout, blocked high-priority tests, stale catalog rules, and missing restoration evidence.
- Runbooks must cover test-engine failover, unsafe test override, self-care burst control, post-change validation failure, and diagnostic evidence replay.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for Service Test And Diagnostics into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Service Test And Diagnostics workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit service test and diagnostics state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around service-test-and-diagnostics using TMF653, TMF638, TMF639, TMF621, TMF641, TMF640. Command APIs for Service Test And Diagnostics should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Service Test And Diagnostics should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Service Test And Diagnostics should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for diagnostic catalog safety policy, raw measurement evidence pointer, multi-engine orchestration, customer-safe result projection, and test-engine health because TMF653 does not define these... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist service test and diagnostics record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Service Test And Diagnostics; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Activation and fulfillment provide service order and activation evidence for pre/post-activation testing while Diagnostics owns diagnostic request/result records., Inventory And Topology provides service/resource targets and... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Service Test And Diagnostics. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Service Test And Diagnostics. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for service test and diagnostics record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates incident, ticket, activation, change, self-care, SLA, and restoration diagnostic journeys.
2. Architecture owner validates TMF653 alignment, extension APIs, test-engine adapters, event contracts, and app boundary with activation and inventory.
3. QA owner covers unsafe tests, timeouts, partial results, stale inventory, self-care masking, SLA export, and restoration validation.
4. Operations owner validates diagnostic queues, dashboards, test-engine runbooks, retry policy, and shift-handover evidence.
5. Data steward validates diagnostic catalog taxonomy, measurement lineage, result confidence, and retention class.
6. Compliance owner validates privileged test audit, privacy controls, legal hold, and regulatory/SLA evidence integrity.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: (none captured in tmf-api-ddl-reviews).
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.

## Data fit

- Owns schema `noc_and_assurance`; the V001 migration lists the owned tables: (none captured).
- Source: [database/postgres/suites/ts_oss_operations_assurance/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Assisted path: Not applicable — feature is persona-driven happy path; assisted path is owned by exception / approval features.
- Automated path: Not applicable — feature is persona-driven workflow; automated path is owned by integrations with the demand pipeline.
- Exception path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Bulk path: Not applicable — feature operates per-planning-record rather than at bulk scale; bulk import is owned by other planning features.
- Historical path: Not applicable — feature creates forward-looking planning records; historical correction is owned by `forecast-actualization-and-benefits-realization`.
- Multi-tenant path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Regulatory path: Not applicable — feature consumes private planning evidence with no regulator-facing artefact at this stage; the suite retains `## Compliance, Security, And Privacy` for tenant-level controls.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-NOT-CAPTURED): Not applicable — no stem-shaped ACs captured.
- Proved by: documentation only.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
