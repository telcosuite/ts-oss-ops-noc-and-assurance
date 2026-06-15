| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Major Incident And War Room Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `major-incident-and-war-room`

## Feature Intent

Major Incident And War Room owns the command session, role assignment, decision timeline, escalation path, customer/regulatory impact evidence, communication cadence, restoration checkpoint, and closure control for high-severity incidents that require coordinated NOC, domain, field, vendor, service owner, care, SLA, and compliance response.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Major incident declaration | Incident commander | Incident is promoted or demoted using severity, customer, SLA, regulatory, safety, and executive-impact thresholds. |
| War-room session | Incident commander | Bridge, participants, roles, decisions, actions, and handovers are managed from one command timeline. |
| Operational action log | Communications manager | Internal and customer-facing updates are aligned to incident status and approved wording. |
| Escalation decision | Service owner | Domain SME, vendor, field, executive, regulator, and enterprise customer escalations are time-bound. |
| Closure and post-incident review | Compliance officer | Restoration evidence, RCA owner, lessons learned, and regulatory record are complete. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| Incident commander | Run the major incident from declaration through closure. | Command decisions, owners, timers, and handovers are auditable. |
| NOC analyst | Maintain real-time technical status and alarm/correlation changes. | Command team sees current service impact and restoration blockers. |
| Network domain SME | Provide diagnosis, workaround, rollback, and restoration options. | Technical decisions are attached to evidence and accountable owners. |
| Communications manager | Issue internal, customer, partner, enterprise, and regulatory-ready updates. | Status cadence and message approval are controlled. |
| Compliance/regulatory officer | Track reportability, legal hold, and evidence sufficiency. | Outage obligations can be met without reconstructing evidence after the event. |

## Core Scenarios

- A regional transport failure crosses major-incident threshold and opens a war room with NOC, transport SME, field dispatcher, service owner, care, communications, and compliance roles.
- Incident severity escalates when enterprise emergency services are affected; the command timeline records threshold, decision, and notification action.
- A war room spans shift change; handover records open actions, decisions, blockers, and next update cadence.
- An emergency rollback restores traffic; closure waits for restoration validation and customer communication update.
- Post-incident review creates RCA, known-error, change, capacity, and compliance follow-up actions.

## Workflow

1. **Trigger:** Incident severity threshold, customer impact threshold, regulatory threshold, executive request, repeated escalation breach, or incident commander action declares a major incident.
2. **Validation:** War Room validates active incident, severity rationale, impact evidence, role coverage, tenant/region scope, customer-safe communication policy, and legal-hold need.
3. **Command:** Incident commander assigns roles, opens bridge, sets cadence, records decisions, tracks actions, and links alarm, correlation, ticket, SLA, field, change, vendor, and communication evidence.
4. **Escalation:** Service owner and communications manager escalate to domain SME, field, vendor, enterprise customer, regulator, executive, or billing/SLA owner according to policy.
5. **Restoration:** War Room records restoration checkpoints, validation evidence, customer impact reduction, communications update, and downgrade/closure decision.
6. **Review:** Post-incident review captures RCA, known-error, problem backlog, change/capacity/design feedback, compliance evidence, and accountable action owners.

## Acceptance Criteria

1. Given an incident crosses major threshold, when major incident is declared, then the war-room session is created with commander, roles, bridge reference, severity rationale, impact evidence, and communication cadence.
2. Given a role is missing for a required major-incident function, when declaration occurs, then the session opens with a role gap action and escalation owner.
3. Given customer impact changes during the incident, when correlation recalculates impact, then the war-room timeline records changed impact, confidence, affected customer/service counts, and communication action.
4. Given a domain SME recommends rollback or emergency change, when the decision is approved, then the war room links action owner, approval, risk, execution reference, and rollback/restoration evidence.
5. Given a communications manager issues an update, when the update is approved, then the incident timeline stores channel, audience, text version, approver, send time, and delivery reference.
6. Given shift handover occurs, when the commander transfers ownership, then open actions, decisions, evidence, next update time, and role assignments are acknowledged by incoming owner.
7. Given restoration is claimed, when closure is requested, then war-room closure requires restoration validation, customer impact update, SLA/regulatory evidence status, and RCA owner.
8. Given post-incident review identifies follow-up actions, when the review closes, then problem, known-error, change, capacity, design, automation, or compliance tasks are created with owners and due dates.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Major incident declared from estimated impact | Label evidence as estimated, restrict regulatory export, and require confirmed impact checkpoint. |
| Competing incident commanders | Enforce single active commander and record delegation or transfer decisions. |
| Bridge/tool outage | Continue command timeline manually, queue events for replay, and preserve bridge outage evidence. |
| Confidential customer affected | Mask customer identity in broad bridge views and expose only to authorized enterprise/service owner roles. |
| Regulator notification threshold changes | Recalculate reportability and store policy version used for the decision. |
| Downgrade before customer impact clears | Require commander approval and service owner/compliance visibility with downgrade rationale. |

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

Related TMF APIs: [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF667 Document](../../../../../references/tmforum-open-apis/openapi-specs/TMF667_Document).

- TMF724 covers the controlling incident, severity, status, related entities, notes, and notifications.
- War-room events must include `majorIncidentDeclared`, `warRoomOpened`, `warRoomRoleAssigned`, `warRoomDecisionRecorded`, `majorIncidentUpdateApproved`, `warRoomHandoverCompleted`, `majorIncidentRestored`, and `postIncidentReviewClosed`.
- Extension API is required for command session roles, bridge state, action log, communication cadence, decision register, handover, and post-incident action management because TMF724 does not define a war-room operating model.
- Data must store incident reference, commander, roles, bridge references, decision log, action log, communication versions, impact snapshots, evidence packages, legal hold state, and review actions.

## Integrations And Handoffs

- Incident Management remains the operational incident master; War Room extends command controls and evidence for major incident operation.
- Correlation, alarm, diagnostics, remediation, field, change, vendor, SLA, communications, care, self-care, data platform, and compliance apps send or receive war-room evidence through APIs/events.
- Knowledge And Known Error receives post-incident learning and known-error candidates.
- Billing/SLA credit processes consume approved incident/outage and SLA evidence but do not own the incident timeline.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- War-room updates, action logs, and impact changes must be near-real-time during high-volume major incidents and resilient to bridge/event outages.
- Command timeline search and export must handle long-running incidents, many participants, frequent updates, and large evidence attachments.
- War-room views must support time-zone localization, accessible severity/status indicators, mobile shift participation, and role-aware redaction.
- Major incident controls must remain available during regional failover and degraded integrations.

## Security, Privacy, And Compliance

- War-room access must enforce least privilege, tenant isolation, customer confidentiality, executive information controls, legal hold, retention, and immutable decision audit.
- Regulatory outage evidence must include declaration, impact, notification, restoration, RCA, and policy-version data.
- Privileged remediation and communication approvals must capture commander, approver, reason, affected entity, and rollback or correction evidence.

## Observability And Operations

- Dashboards must show active major incidents, role gaps, action aging, communication cadence, impact trend, restoration blockers, regulatory reportability, and post-incident action aging.
- Alerts must detect missed update cadence, unassigned commander, expired action, communication approval backlog, restoration validation gap, and legal-hold failure.
- Runbooks must cover declaration, escalation, bridge outage, communications approval, commander handover, regulator notification, downgrade, closure, and post-incident review.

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

This refinement converts the feature review material for Major Incident And War Room into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Major Incident And War Room workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit major incident and war room state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around major-incident-and-war-room using TMF724, TMF642, TMF621, TMF681, TMF667. Command APIs for Major Incident And War Room should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Major Incident And War Room should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Major Incident And War Room should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for command session roles, bridge state, action log, communication cadence, decision register, handover, and post-incident action management because TMF724 does not define a war-room operating... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist major incident and war room record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Major Incident And War Room; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Incident Management remains the operational incident master; War Room extends command controls and evidence for major incident operation., Correlation, alarm, diagnostics, remediation, field, change, vendor, SLA, communications... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Major Incident And War Room. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Major Incident And War Room. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for major incident and war room record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates major incident declaration, command, communication, handover, restoration, and post-incident review journeys.
2. Architecture owner validates TMF724 alignment, war-room extension APIs, event contracts, and handoff boundaries with communications, compliance, SLA, field, and change apps.
3. QA owner covers estimated impact, role gap, handover, communication cadence, emergency rollback, downgrade, closure gate, and legal hold scenarios.
4. Operations owner validates command dashboards, runbooks, escalation timers, war-room export, and shift handover.
5. Data steward validates impact snapshot lineage, action ownership, evidence retention class, and post-incident action references.
6. Compliance owner validates reportability, legal hold, regulatory evidence, privileged decisions, and communication approval audit.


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
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
