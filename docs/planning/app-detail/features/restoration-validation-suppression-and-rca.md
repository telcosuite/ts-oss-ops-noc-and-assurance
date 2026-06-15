| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Restoration Validation Suppression And RCA Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `restoration-validation-suppression-and-rca`

## Feature Intent

Restoration Validation Suppression And RCA owns the post-restoration assurance controls that prove service recovery, govern alarm suppression, capture root-cause analysis, reuse known errors, and create accountable problem, change, capacity, design, vendor, automation, SLA, regulatory, or compliance follow-up evidence after an incident, outage, or maintenance event.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Restoration validation package | Incident commander | Restoration is accepted only with alarm clear, diagnostics, performance, field, customer impact, or service-quality evidence. |
| Suppression rule or instance | Maintenance coordinator | Alarm suppression is approved, scoped, time-bound, reversible, and visible for audit. |
| RCA record | Service assurance engineer | Root cause, contributing factors, detection, mitigation, restoration, prevention, and evidence are documented. |
| Known-error reuse | Network domain SME | Known error is linked, updated, or created with approved workaround and permanent fix path. |
| Post-incident action | Service owner | Problem, change, capacity, design, vendor, automation, SLA, or compliance actions are assigned and tracked. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| Incident commander | Decide whether restoration is proven and incident can close. | Closure uses objective evidence and preserves customer/regulatory proof. |
| Maintenance coordinator | Suppress expected maintenance alarms and unsuppress after window. | Planned work avoids false noise without hiding unplanned service impact. |
| Service assurance engineer | Complete RCA and improvement actions. | Root cause and prevention actions feed service problem, change, design, capacity, and automation backlogs. |
| SLA manager | Use restoration and RCA evidence for breach, credit, or service review. | Commercial feedback is based on validated outage duration and affected services. |
| Compliance officer | Retain outage, RCA, suppression, and restoration evidence. | Regulatory and audit obligations can be met with traceable records. |

## Core Scenarios

- An incident is technically fixed but diagnostics still fail for a subset of enterprise services; restoration validation blocks closure and updates customer impact.
- A maintenance window suppresses alarms for a planned router reload; suppression expires automatically and missed unsuppression creates an operational alert.
- RCA identifies a recurring software defect; known-error article is created and problem/change actions are assigned.
- A field repair clears alarms but performance remains degraded; restoration package stays failed until quality evidence recovers.
- Regulatory outage report requires exact raise, restoration, notification, and evidence timestamps; package exports retained proof.

## Workflow

1. **Trigger:** Incident restoration claim, alarm clear, maintenance window start/end, change completion, field completion, diagnostic pass/fail, performance recovery, or RCA due date starts validation.
2. **Validation:** Restoration controls verify required evidence by service type, severity, SLA, customer impact, regulatory obligation, suppression state, and lifecycle policy.
3. **Suppression:** Maintenance coordinator creates, approves, starts, extends, ends, or cancels scoped suppression with affected resources/services, window, reason, and approver.
4. **RCA:** Service assurance engineer records root cause, timeline, contributing factors, detection gap, mitigation, permanent fix, known error, evidence, and follow-up actions.
5. **Handoff:** RCA and validation evidence create or update service problem, known error, change, capacity/design feedback, automation runbook, vendor action, SLA evidence, communication correction, or compliance task.
6. **Closure:** Package closes when restoration criteria, suppression cleanup, RCA decision, post-incident actions, customer/SLA/regulatory evidence, and retention controls are complete.

## Acceptance Criteria

1. Given an incident owner claims restoration, when validation rules run, then the package requires configured evidence such as alarm clear, diagnostic pass, performance recovery, field completion, customer impact reduction, or service-quality score.
2. Given required evidence is missing, when incident closure is attempted, then closure is blocked or requires commander exception with reason, approver, affected services, and follow-up action.
3. Given a maintenance suppression is approved, when the window starts, then matching alarms are marked suppressed with suppression ID, scope, approver, expected alarm classes, and expiry.
4. Given a suppressed alarm indicates impact outside approved scope, when the alarm is received, then suppression is bypassed and NOC triage receives the alarm with maintenance context.
5. Given a suppression window ends, when matching alarms remain active, then the NOC receives unsuppression and restoration validation alerts.
6. Given RCA is completed, when the record is submitted, then root cause, contributing factors, evidence links, known-error status, prevention actions, owners, and due dates are captured.
7. Given RCA identifies a known error, when the known error is linked, then care guidance, troubleshooting steps, workaround, and permanent fix references are updated through knowledge controls.
8. Given a regulatory or SLA export is requested, when the package is complete, then restoration time, customer impact, suppression state, RCA summary, communication evidence, and audit metadata are available.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Alarm clears but service tests fail | Keep incident/outage in restoration pending state and route diagnostics or remediation action. |
| Suppression hides unplanned impact | Require suppression bypass, notify NOC and maintenance coordinator, and preserve exception evidence. |
| RCA owner misses due date | Escalate to service owner and compliance user where required by incident severity or regulation. |
| Maintenance window extended repeatedly | Require reapproval, customer communication review, and regulatory impact check. |
| Conflicting root-cause narratives | Preserve alternate hypotheses, evidence, and final approver decision. |
| Evidence under legal hold | Prevent deletion or alteration and expose hold status in RCA and export views. |

## Suite Gap Review Closure Addendum

Source review: [04 Oss Operations Assurance Gap Review](../../../../suite-gap-reviews/04-oss-operations-assurance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| High | RCA-to-problem-to-known-error closed loop. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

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

Related TMF APIs: [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF653 Service Test Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF656 Service Problem Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement), [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF667 Document](../../../../../references/tmforum-open-apis/openapi-specs/TMF667_Document).

- TMF642 supports alarm suppression state, acknowledgement, clear evidence, and alarm lifecycle references where available.
- Restoration/RCA events must include `restorationValidationRequested`, `restorationValidationPassed`, `restorationValidationFailed`, `suppressionCreated`, `suppressionExpired`, `suppressionBypassed`, `rcaOpened`, `rcaCompleted`, and `postIncidentActionCreated`.
- Extension API is required for restoration validation packages, suppression policy workflow, RCA record, evidence checklist, and post-incident action tracking because no single TMF API defines these controls.
- Data must store validation criteria, evidence references, alarm suppression scope, RCA timeline, root-cause taxonomy, known-error links, action owners, legal hold state, and export history.

## Integrations And Handoffs

- Incident, alarm, diagnostics, performance/SLA, field, change, maintenance, communications, and outage packages provide restoration and suppression evidence.
- Knowledge And Known Error receives RCA and known-error updates; Service Problem Management receives unresolved or recurring RCA actions.
- Capacity planning, network design, change management, vendor management, automation, billing/SLA credit, and compliance consume post-incident actions and evidence.
- Data platform consumes curated RCA, suppression, and restoration measures for service improvement reporting without mastering operational records.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Restoration validation must run fast enough for incident closure decisions and support batch validation for large outage impact packages.
- Suppression matching must handle maintenance alarm volume without delaying unsuppressed critical alarms.
- RCA and evidence export must support large timelines, attachments, legal hold, and long retention periods.
- Validation and RCA views must be accessible, time-zone aware, and role-aware for NOC, care, enterprise, and compliance users.

## Security, Privacy, And Compliance

- Suppression approval, override, extension, force clear, RCA closure, and evidence export require role-based permission, reason capture, and immutable audit.
- Customer impact, enterprise service, vendor-confidential, lawful intercept, and security-sensitive evidence must be masked by purpose and role.
- Regulatory outage and SLA evidence must preserve restoration timing, suppression state, RCA approval, communication history, and legal-hold status.

## Observability And Operations

- Dashboards must show restoration pending count, validation failure rate, stale suppression, bypassed suppression, RCA aging, overdue actions, known-error reuse, and regulatory/SLA export status.
- Alerts must detect expired suppression with active alarms, missing restoration evidence, failed validation, overdue RCA, repeated maintenance extensions, and evidence export failure.
- Runbooks must cover restoration exception approval, suppression rollback, mistaken suppression, RCA escalation, known-error update, and legal-hold export.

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

This refinement converts the feature review material for Restoration Validation Suppression And RCA into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Restoration Validation Suppression And RCA workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit restoration validation suppression and rca state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around restoration-validation-suppression-and-rca using TMF642, TMF653, TMF656, TMF724, TMF681, TMF667. Command APIs for Restoration Validation Suppression And RCA should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Restoration Validation Suppression And RCA should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Restoration Validation Suppression And RCA should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed... Extension API is required for restoration validation packages, suppression policy workflow, RCA record, evidence checklist, and post-incident action tracking because no single TMF API defines these controls. Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist restoration validation suppression and rca record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Restoration Validation Suppression And RCA; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Incident, alarm, diagnostics, performance/SLA, field, change, maintenance, communications, and outage packages provide restoration and suppression evidence., Knowledge And Known Error receives RCA and known-error updates; Service... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Restoration Validation Suppression And RCA. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Restoration Validation Suppression And RCA. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for restoration validation suppression and rca record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates restoration-gated closure, maintenance suppression, RCA, known-error reuse, SLA/regulatory export, and post-incident action journeys.
2. Architecture owner validates TMF642/TMF653/TMF656/TMF724 usage, extension APIs, event contracts, and handoff boundaries with change, performance/SLA, knowledge, and compliance.
3. QA owner covers failed validation, suppression bypass, suppression expiry, RCA conflict, overdue action, legal hold, and export scenarios.
4. Operations owner validates restoration dashboards, suppression alerts, RCA queues, runbooks, and shift-handover evidence.
5. Data steward validates root-cause taxonomy, validation evidence lineage, suppression scope, and post-incident action references.
6. Compliance owner validates audit, legal hold, regulatory outage evidence, SLA evidence, and privileged-action controls.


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
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: Not applicable — feature is persona-driven workflow; automated path is owned by integrations with the demand pipeline.
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
