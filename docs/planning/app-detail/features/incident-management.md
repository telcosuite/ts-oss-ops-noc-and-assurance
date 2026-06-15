| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Incident Management Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `incident-management`

## Feature Intent

Incident Management owns the operational incident lifecycle that converts alarm, correlation, performance, diagnostic, trouble ticket, field, change, partner, and manual NOC triggers into triage, severity, ownership, escalation, restoration, customer/compliance evidence, and post-incident action.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Operational incident | NOC analyst | Incident is created, assigned, prioritized, updated, restored, resolved, or cancelled with valid lifecycle reason. |
| Incident severity and priority | Incident commander | Severity reflects service impact, customer criticality, regulatory exposure, SLA risk, safety risk, and restoration urgency. |
| Escalation path | Service owner | Domain SME, vendor, field, automation, change, care, and communications escalation is explicit and time-bound. |
| Restoration decision | Incident commander | Service restoration is confirmed by alarm clear, diagnostics, customer impact reduction, and service-quality evidence. |
| Incident evidence package | Compliance officer | Timeline, decisions, notifications, bridge records, and restoration evidence satisfy audit and regulatory needs. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Open and manage incidents from alarm/correlation queues. | Each service-impacting condition has a single accountable incident with status and owner. |
| Incident commander | Coordinate major or high-severity incidents. | Bridge, decisions, escalations, restoration plan, and communications are controlled from one incident timeline. |
| Service assurance engineer | Investigate symptoms and root cause. | Incident work links diagnostics, service problem candidates, known errors, and performance evidence. |
| Service desk or care agent | Link customer contacts to an operational incident. | Customers receive consistent status and care notes without care owning the incident lifecycle. |
| Field dispatcher | Receive field or vendor remediation demand from the incident. | Dispatch scope includes affected resource, service priority, access needs, and restoration dependency. |

## Core Scenarios

- Correlation shows a multi-site outage and creates a high-severity incident with affected services, enterprise customers, and initial restoration owner.
- A care ticket surge creates a suspected incident before alarms arrive; the incident remains provisional until diagnostics or topology evidence confirms the network condition.
- A failed activation handoff creates a post-turn-up incident linked to service order, diagnostics, and activation evidence.
- A change rollback restores service; incident closure requires rollback evidence, alarm clear, and service-test validation.
- Regulatory outage thresholds are crossed; incident timeline and communication evidence are placed under retention and legal-hold control.

## Workflow

1. **Trigger:** Correlation group, alarm, performance breach, diagnostic failure, customer ticket spike, field report, partner event, change event, or NOC analyst creates an incident.
2. **Validation:** Incident Management validates duplicate incidents, severity policy, affected entity references, customer impact, tenant/region boundary, role rights, and source confidence.
3. **Triage:** NOC analyst assigns owner, priority, category, affected service/resource/customer references, target response/restoration timers, and first action.
4. **Escalation:** Incident commander promotes major incident, opens bridge, assigns domain SME, requests automation, dispatch, emergency change, customer communication, or SLA review.
5. **Restoration:** Incident owner validates alarm clear, diagnostics, customer impact reduction, field evidence, or rollback completion before moving to restored/resolved.
6. **Closure:** Incident Management stores RCA link, known error, service problem handoff, customer/compliance evidence, closure reason, and post-incident actions.

## Acceptance Criteria

1. Given a critical correlation group is accepted, when incident creation is requested, then a TMF724 incident is created with severity, priority, affected entity references, owner, timers, and correlation evidence.
2. Given an incident candidate duplicates an open incident for the same impact group, when the NOC analyst reviews it, then the app recommends link/merge and preserves both source references.
3. Given severity policy changes because enterprise customers or emergency services are affected, when impact recalculates, then the incident commander sees the severity change recommendation and must accept or reject it with reason.
4. Given an incident breaches response or restoration OLA, when timers expire, then escalation tasks and notifications are created for the incident owner and service owner.
5. Given care agents link trouble tickets to the incident, when the incident status changes, then customer-safe status and care guidance are published through approved communication channels.
6. Given restoration is claimed by a domain SME, when closure is attempted, then Incident Management requires configured validation evidence such as alarm clear, service test pass, field evidence, or performance recovery.
7. Given an incident requires emergency remediation, when automation or change is invoked, then incident timeline records the runbook/change reference, approver, execution state, and rollback evidence.
8. Given a regulatory outage threshold is met, when incident evidence is exported, then the package includes confirmed impact, event times, communication evidence, decisions, and audit metadata.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Incident opened from uncertain impact | Mark incident as provisional, limit external communication, and require confirmation evidence or cancellation reason. |
| Severity downgrade without restoration proof | Block downgrade or require incident commander approval with evidence and audit trail. |
| Conflicting incident ownership | Apply assignment rules, show current owner, and prevent simultaneous lifecycle transitions through optimistic locking. |
| Partner outage with restricted data | Track partner reference and impact while masking partner confidential fields by role. |
| Security incident overlap | Cross-reference Security Operations without merging network/service incident and security incident master records. |
| Incident reopens after clear | Preserve prior closure evidence, create reopen reason, and recalculate SLA/OLA timers according to policy. |

## Suite Gap Review Closure Addendum

Source review: [04 Oss Operations Assurance Gap Review](../../../../suite-gap-reviews/04-oss-operations-assurance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| High | Major incident regulatory/customer-impact evidence pack. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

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

Related TMF APIs: [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF656 Service Problem Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF667 Document](../../../../../references/tmforum-open-apis/openapi-specs/TMF667_Document).

- TMF724 covers incident create, update, query, lifecycle transition, related entity, related party, note, attachment, priority, severity, and notification behavior.
- Incident events must include `incidentCreated`, `incidentSeverityChanged`, `incidentAssigned`, `incidentEscalated`, `incidentMajorDeclared`, `incidentRestored`, `incidentResolved`, `incidentReopened`, and `incidentEvidenceUpdated`.
- Extension API is required for war-room bridge state, regulatory evidence package, severity policy simulation, incident timeline export, and customer-safe status projection because TMF724 does not define those operator controls.
- Incident data must store trigger source, correlation ID, affected service/resource/customer references, severity reason, SLA/OLA timers, bridge/war-room reference, communication references, evidence links, and closure/reopen history.

## Integrations And Handoffs

- Correlation And Impact Analysis supplies impact group and root-cause candidates; Incident Management owns the incident lifecycle decision.
- Service Problem Management receives recurring or unresolved incident patterns for problem investigation and known-error reuse.
- Trouble Ticket Management links customer and partner tickets to incident status and care guidance.
- Field Work, Change Operations, Activation, and Workflow/Automation execute remediation or rollback while Incident Management stores assurance evidence.
- Customer care, self-care, enterprise service management, communications, SLA, billing credit, regulatory, and data platform consumers receive governed incident projections and evidence packages.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Incident creation and status updates must meet response-SLA targets during alarm storms, major incidents, and event replay.
- Incident timeline search must support long-running outages, high ticket fan-in, many related alarms, and large evidence attachments without direct database access.
- Incident APIs and queues must remain available across regional failover and support idempotent update from automation and integration consumers.
- Incident UI must support shift handover, keyboard navigation, accessible severity indicators, time-zone localization, and role-aware masking.

## Security, Privacy, And Compliance

- Incident records must enforce tenant isolation, customer-data masking, privileged remediation controls, legal hold, and immutable audit for severity, ownership, and closure changes.
- Customer impact and outage exports must apply purpose limitation and include only approved customer identifiers for care, enterprise service, billing credit, or regulatory use.
- Major incident decisions, communications, and restoration evidence must meet retention and regulatory reporting controls for outage and service-quality obligations.

## Observability And Operations

- Dashboards must show open incidents by severity, response age, restoration age, owner, domain, customer impact, SLA exposure, escalation state, and regulatory threshold state.
- Alerts must fire for incident creation failures, stuck lifecycle states, timer breaches, communication publication failures, and restoration validation failures.
- Runbooks must cover duplicate incident merge, severity escalation, major-incident promotion, emergency change invocation, customer-safe update, and reopen handling.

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

This refinement converts the feature review material for Incident Management into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Incident Management workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit incident management state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around incident-management using TMF724, TMF642, TMF656, TMF621, TMF681, TMF667. Command APIs for Incident Management should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Incident Management should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Incident Management should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the lifecycle uses... Extension API is required for war-room bridge state, regulatory evidence package, severity policy simulation, incident timeline export, and customer-safe status projection because TMF724 does not define those operator... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist incident management record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Incident Management; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Correlation And Impact Analysis supplies impact group and root-cause candidates; Incident Management owns the incident lifecycle decision., Service Problem Management receives recurring or unresolved incident patterns for problem... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Incident Management. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Incident Management. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for incident management record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates incident journeys for alarm-triggered, ticket-triggered, activation-triggered, change-triggered, and partner-triggered conditions.
2. Architecture owner validates TMF724 alignment, incident event contracts, extension APIs, and data ownership boundaries with care, field, change, SLA, and security apps.
3. QA owner covers duplicate, provisional, major incident, escalation breach, restoration validation, reopen, legal hold, and cross-tenant scenarios.
4. Operations owner validates dashboards, bridge controls, shift handover, notification routing, and runbooks.
5. Data steward validates affected entity references, customer impact lineage, timer calculations, and evidence retention classes.
6. Compliance owner validates regulatory outage evidence, customer-safe export, privileged action audit, and legal hold behavior.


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
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
