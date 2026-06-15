| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Alarm Intake And Normalization Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `alarm-intake-and-normalization`

## Feature Intent

Alarm Intake And Normalization owns the normalized alarm lifecycle that lets the NOC analyst trust severity, probable cause, affected resource, source timestamp, acknowledgement state, suppression state, and clear condition across NMS/EMS, probes, cloud observability, activation platforms, partner domains, and synthetic monitoring feeds.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Normalized alarm record | NOC analyst | Raw source alarm is accepted, rejected, deduplicated, enriched, suppressed, acknowledged, cleared, or correlated with auditable reason. |
| Alarm normalization rule | Network domain SME | Vendor severity, probable cause, resource identifier, location, and technology taxonomy map to the NOC severity model without changing source-system authority. |
| Alarm storm control | Incident commander | Alarm flood is rate-limited, clustered, and protected from hiding new critical customer-impacting alarms. |
| Maintenance suppression state | Maintenance coordinator | Planned maintenance alarms are suppressed only within an approved window and remain available for restoration evidence. |
| Data quality exception | Data steward | Unknown resource IDs, stale topology links, malformed payloads, and duplicate external IDs are queued for correction. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Triage live alarms by severity, technology, region, customer impact, and age. | Critical service-affecting alarms reach the correct queue within the intake latency target. |
| Incident commander | Recognize an alarm storm or mass outage candidate. | Major-incident review starts with an evidence-backed alarm cluster and timeline. |
| Network domain SME | Validate normalization mappings for access, transport, core, cloud, IT, and partner domains. | Vendor-specific alarm semantics are preserved while NOC users see one operational vocabulary. |
| Service desk or care agent | See whether a customer trouble contact is linked to a known network alarm. | Care guidance references a normalized alarm or outage package without exposing restricted network details. |
| SRE or automation engineer | Trigger runbooks from safe alarm classes. | Automation receives idempotent alarm events with source, confidence, suppression, and rollback context. |

## Core Scenarios

- NMS/EMS sends duplicate link-down alarms for the same resource during a fiber cut; the alarm intake pipeline deduplicates by source ID, resource ID, probable cause, and event time while preserving every raw event as evidence.
- A radio access vendor sends severity `warning` for cell outage while the operator policy treats the affected service as critical; normalization raises operational severity using resource criticality from inventory and approved policy.
- A maintenance window suppresses expected alarms for a router reload; an unexpected downstream customer-impacting alarm outside the maintenance scope remains visible and can create an incident.
- A cloud observability alarm lacks an inventory resource ID; the data steward receives an exception and the NOC analyst sees the alarm with reduced topology confidence rather than losing the event.
- An alarm clears before triage; the normalized alarm remains searchable for restoration validation, SLA evidence, and RCA.

## Workflow

1. **Trigger:** Alarm adapter, event bus, observability platform, activation platform, partner gateway, or manual NOC entry submits a raw alarm with source reference, event time, perceived severity, probable cause, and resource identifier.
2. **Validation:** Alarm Intake validates payload schema, source trust level, tenant or region boundary, duplicate key, supported version, event ordering, and whether the resource/service reference can be confirmed through inventory/topology.
3. **Normalization:** Alarm Intake maps vendor fields to TMF642-aligned alarm fields, applies severity and probable-cause policy, stamps source confidence, and links maintenance suppression or correlation candidates.
4. **Triage handoff:** Alarm Intake publishes normalized alarm events for correlation, incident creation, service problem evaluation, trouble ticket visibility, diagnostics, automation, and outage communication.
5. **Exception:** Malformed payloads, unknown resources, stale event versions, and source outages move to an alarm intake exception queue with replay controls and data steward ownership.
6. **Closure evidence:** Alarm Intake stores clear state, clear reason, operator acknowledgement, suppression history, raw payload pointer, and correlation ID for incident, SLA, regulatory, and RCA evidence.

## Acceptance Criteria

1. Given a trusted NMS sends a valid critical alarm, when Alarm Intake receives the payload, then the normalized TMF642 alarm is created with source ID, resource reference, probable cause, severity, event time, tenant, and correlation ID.
2. Given duplicate alarms arrive from the same source and resource, when the deduplication window is active, then the NOC alarm queue shows one operational alarm with increment count, latest event time, and raw event evidence.
3. Given an alarm matches an approved maintenance suppression window, when the alarm is normalized, then the alarm is marked suppressed with maintenance window ID, suppression reason, and visibility for restoration validation.
4. Given a source alarm references an unknown resource, when inventory lookup fails, then Alarm Intake accepts the alarm only as unverified, opens a data quality exception, and prevents automated remediation until a domain SME confirms the reference.
5. Given an alarm source sends out-of-order clear and raise events, when event ordering metadata is evaluated, then Alarm Intake preserves both events and keeps the alarm lifecycle in the highest-confidence current state.
6. Given the event bus is unavailable, when alarm ingestion uses asynchronous retry, then Alarm Intake stores retry state, idempotency key, DLQ reason, and operator replay action.
7. Given a NOC analyst acknowledges or comments on an alarm, when the action is saved, then the alarm timeline records actor, role, timestamp, reason, before/after state, and downstream event publication.
8. Given an alarm storm exceeds configured volume thresholds, when storm control activates, then the NOC analyst sees storm summary, protected critical exceptions, intake lag, and suppressed event count without losing raw event evidence.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Malformed vendor payload | Reject or quarantine the alarm with source, schema error, payload hash, and adapter owner; do not create an operational alarm without mandatory fields. |
| Cross-tenant source reference | Block alarm visibility and mutation outside the tenant or region boundary and record the access-control decision. |
| Flapping alarm | Keep lifecycle history, calculate flap count, support dampening policy, and avoid opening repeated incidents without correlation review. |
| Clock skew between source and platform | Preserve source time and platform receipt time and use configured source trust for ordering decisions. |
| Security-originated alarm | Route security incident context to Security Operations while allowing NOC-only network impact evidence where policy permits. |
| Partial outage in topology service | Continue intake with degraded enrichment, flag confidence level, and queue reconciliation once topology projections recover. |

## Suite Gap Review Closure Addendum

Source review: [04 Oss Operations Assurance Gap Review](../../../../suite-gap-reviews/04-oss-operations-assurance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Critical | Customer/service impact confidence model for incidents and outages. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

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

Related TMF APIs: [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF638 Service Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639 Resource Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication).

- TMF642 covers alarm create, update, query, acknowledgement, clear, comment, related party, affected entity, and alarm state notifications.
- Alarm Intake events must include `alarmRaised`, `alarmUpdated`, `alarmAcknowledged`, `alarmSuppressed`, `alarmUnsuppressed`, `alarmCleared`, `alarmExceptionRaised`, and `alarmReplayRequested` semantics using the platform event envelope.
- Extension API is required for adapter health, storm-control policy, raw payload evidence pointer, normalization rule test, DLQ replay, and source-confidence scoring because TMF642 does not define those NOC platform controls.
- Alarm data must store external alarm ID, source system, source event ID, event version, source time, receipt time, severity, probable cause, resource/service/customer impact references, suppression reference, operator action, and evidence retention class.

## Integrations And Handoffs

- Inventory And Topology provides resource, service, site, topology, and product inventory references through TMF638/TMF639 projections; Alarm Intake never masters those records.
- Change And Maintenance Operations provides approved maintenance windows and freeze controls used for suppression decisions.
- Performance, Quality, And SLA may submit threshold alarms and consumes normalized alarm evidence for service-quality and SLA calculations.
- NMS/EMS, probes, cloud observability, activation, partner gateways, and SIEM/SOAR integrate through adapters that expose health, replay, and source trust state to the NOC.
- Customer care, self-care, and communications consume only customer-safe alarm/outage projections, not raw restricted network payloads.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Alarm Intake must sustain planned peak alarm volume, alarm-storm burst volume, and DLQ replay volume without blocking critical alarm visibility.
- Normalized alarm creation latency must support NOC triage targets, with separate SLOs for raw receipt, normalization, enrichment, correlation publication, and UI queue update.
- Alarm storage, search, and timelines must remain available during adapter outage, event bus retry, topology projection lag, and regional failover.
- Alarm views must support localization of time zone, severity labels, and operator notes while preserving canonical severity values.
- Alarm queues must be keyboard-accessible and screen-reader usable for high-frequency NOC workflows.

## Security, Privacy, And Compliance

- Alarm Intake must mask customer identifiers, lawful intercept indicators, security-sensitive node names, and partner-restricted fields by role and purpose.
- Regulatory outage evidence must preserve alarm raise/clear times, affected geography, suppression state, raw event hash, and operator acknowledgement history under legal hold.
- Privileged alarm actions such as force clear, bulk suppress, replay, and normalization rule override require role-based approval, reason capture, and immutable audit evidence.

## Observability And Operations

- Dashboards must show alarm ingest rate, normalization failure rate, DLQ depth, replay age, source adapter health, storm-control state, enrichment confidence, suppression volume, and event publication latency.
- Alerts must fire for silent source adapters, rising malformed payload rate, excessive unknown-resource alarms, event publication failure, and queue lag that threatens incident response targets.
- Runbooks must cover source outage, storm mode, topology projection lag, DLQ replay, normalization rule rollback, and mistaken suppression recovery.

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

This refinement converts the feature review material for Alarm Intake And Normalization into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Alarm Intake And Normalization workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit alarm intake and normalization state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around alarm-intake-and-normalization using TMF642, TMF638, TMF639, TMF681. Command APIs for Alarm Intake And Normalization should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Alarm Intake And Normalization should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Alarm Intake And Normalization should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for adapter health, storm-control policy, raw payload evidence pointer, normalization rule test, DLQ replay, and source-confidence scoring because TMF642 does not define those NOC platform... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist alarm intake and normalization record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Alarm Intake And Normalization; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Inventory And Topology provides resource, service, site, topology, and product inventory references through TMF638/TMF639 projections; Alarm Intake never masters those records., Change And Maintenance Operations provides approved... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Alarm Intake And Normalization. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Alarm Intake And Normalization. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for alarm intake and normalization record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates alarm lifecycle behavior for NOC, service desk, incident command, maintenance suppression, and automation consumers.
2. Architecture owner validates TMF642 alignment, extension APIs, event contracts, ODA ownership boundaries, and private alarm-store access rules.
3. QA owner covers duplicate, storm, suppression, unknown resource, stale event, replay, cross-tenant, and accessibility scenarios.
4. Operations owner validates dashboards, runbooks, alert thresholds, adapter health checks, DLQ replay, and shift-handover evidence.
5. Data steward validates alarm taxonomy, normalization rule governance, retention class, topology confidence, and data quality queues.
6. Compliance owner validates outage evidence, legal hold, privileged-action audit, masking, and regulatory export controls.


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
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
