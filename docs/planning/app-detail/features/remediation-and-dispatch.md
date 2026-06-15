| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Remediation And Dispatch Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `remediation-and-dispatch`

## Feature Intent

Remediation And Dispatch owns the assurance remediation intent, triage decision, safety control, and closure evidence that turn incidents, alarms, service problems, diagnostics, changes, and tickets into automation runbooks, activation rollback, emergency change, field work, vendor escalation, or manual NOC tasks.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Remediation task | NOC analyst | Task is created, assigned, prioritized, executed, failed, cancelled, or closed with evidence. |
| Automation or rollback decision | SRE or automation engineer | Runbook is safe, approved, idempotent, reversible, and tied to incident/problem/change evidence. |
| Field dispatch request | Field dispatcher | Work order scope, location, access, skills, priority, and restoration dependency are ready for field execution. |
| Vendor escalation | Network domain SME | Vendor reference, evidence pack, SLA, and escalation owner are recorded. |
| Closure validation | Incident commander | Remediation task cannot close until diagnostic, alarm, customer impact, or field evidence confirms restoration. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Select and track the right remediation path from incident or alarm triage. | Repair work moves through accountable queues with visible owner and due time. |
| SRE or automation engineer | Execute safe automation or rollback. | Runbooks have guardrails, evidence capture, and rollback status. |
| Field dispatcher | Dispatch field crews for physical repair or site intervention. | Work orders are created with accurate assurance priority and evidence. |
| Network domain SME | Escalate complex faults to vendor or specialist teams. | Vendor escalation includes logs, alarms, diagnostics, topology, and expected response. |
| Incident commander | Confirm restoration and unblock customer communication. | Closure uses objective service evidence rather than task completion alone. |

## Core Scenarios

- Incident diagnostics identify a failed access node; remediation creates a field work order with affected services, site, priority, and restoration validation requirement.
- A known software fault has an approved automation runbook; remediation requests execution and records approval, command output, and rollback status.
- A failed activation causes customer impact; remediation invokes activation rollback through the fulfillment/activation app and stores evidence.
- Emergency change is needed to reroute traffic; remediation links incident, emergency change, CAB bypass approval, and post-change validation.
- Vendor-owned offnet circuit fault requires escalation with customer impact, tests, alarms, and SLA clock evidence.

## Workflow

1. **Trigger:** Incident, alarm, service problem, diagnostic result, change failure, activation fallout, SLA breach, ticket escalation, or NOC analyst creates a remediation task.
2. **Validation:** Remediation validates affected entity, safe action policy, approval need, automation eligibility, field scope, vendor ownership, tenant boundary, and customer/regulatory impact.
3. **Decision:** NOC analyst, SRE, field dispatcher, or domain SME selects automation, rollback, field work, emergency change, vendor escalation, manual command, or no-action workaround.
4. **Execution handoff:** Remediation invokes TMF697 work order, TMF701 process flow, TMF640 activation/configuration, change record, vendor ticket, or runbook while preserving NOC ownership of the assurance task.
5. **Exception:** Failed automation, rejected dispatch, missing access, vendor timeout, unsafe command, or approval denial creates a remediation exception with alternate path.
6. **Closure:** Remediation closes only after execution evidence, restoration validation, customer impact update, incident/ticket/problem update, and audit evidence are complete.

## Acceptance Criteria

1. Given an incident requires field repair, when remediation creates dispatch, then the work order request includes affected resource, site, access notes, priority, evidence, restoration test, and incident reference.
2. Given automation is eligible, when a runbook is selected, then Remediation validates policy, approver, pre-checks, idempotency key, rollback plan, and affected entity scope before execution.
3. Given activation rollback is required, when rollback is requested, then Remediation sends the request to Activation Configuration or fulfillment owner and stores execution state, result, and evidence.
4. Given emergency change is needed, when remediation creates change handoff, then the incident, risk, impact, approval route, rollback, and post-change validation are linked.
5. Given vendor escalation is selected, when the vendor case is opened, then evidence pack, SLA clock, external reference, owner, and update cadence are stored.
6. Given a remediation task fails, when failure is returned, then the task moves to exception queue with failure reason, retry policy, alternate action, and escalation owner.
7. Given a task is complete, when closure is attempted, then the task requires restoration validation evidence and updates the incident/ticket/problem timeline.
8. Given privileged remediation was executed, when audit is reviewed, then actor, approver, command/runbook version, affected resources, output, and rollback result are visible.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Unsafe automation scope | Block execution, require domain SME approval, and preserve failed eligibility evidence. |
| Field dispatch duplicate | Recommend link to existing work order and avoid sending multiple crews for the same physical fault. |
| Vendor escalation has no response | Escalate by contract timer, notify incident commander, and preserve SLA evidence. |
| Remediation completes but service remains degraded | Keep task in validation failed state and reopen incident/ticket/problem handoff. |
| Resource state changes during execution | Pause or revalidate action scope using current inventory/topology and incident impact. |
| Cross-domain ownership conflict | Keep remediation intent in NOC while field, activation, change, or vendor owner executes the domain task. |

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

Related TMF APIs: [TMF697 Work Order](../../../../../references/tmforum-open-apis/openapi-specs/TMF697_Work_Order), [TMF701 Process Flow](../../../../../references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow), [TMF640 Activation Configuration](../../../../../references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration), [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket).

- TMF697 covers field work order handoff, TMF701 covers process/runbook orchestration, and TMF640 covers activation/configuration action or rollback where applicable.
- Remediation events must include `remediationTaskCreated`, `remediationAssigned`, `automationRequested`, `dispatchRequested`, `vendorEscalated`, `remediationFailed`, `remediationCompleted`, and `restorationEvidenceLinked`.
- Extension API is required for remediation recommendation, safety eligibility, evidence pack assembly, privileged command approval, vendor escalation status, and restoration-gate policy because TMF697/TMF701 do not define NOC remediation controls.
- Data must store task source, incident/ticket/problem/alarm/test/change references, selected remediation path, approvals, execution references, evidence, validation result, and closure reason.

## Integrations And Handoffs

- Field Work owns work order execution; Remediation owns assurance priority, evidence pack, and restoration validation dependency.
- Workflow/Automation owns reusable process runtime; Remediation owns domain runbook eligibility and assurance evidence for execution.
- Fulfillment/Activation owns activation rollback execution; Remediation owns the incident-driven rollback request and outcome evidence.
- Change Operations owns change/emergency change lifecycle; Remediation owns incident-to-change handoff evidence and validation dependency.
- Vendor systems, NMS/EMS, observability, SIEM/SOAR, customer care, SLA, billing credit, and communications consume or return remediation evidence through governed APIs/events.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Remediation queues must support major-incident volume, field dispatch bursts, automation retries, and vendor-update polling without delaying incident status changes.
- Remediation handoffs must be idempotent, retryable, observable, and protected from duplicate execution.
- Safety checks must run within incident response targets and expose explainable denial reasons.
- Remediation records must retain large evidence packs and command output according to retention and legal-hold rules.

## Security, Privacy, And Compliance

- Privileged remediation, rollback, command execution, emergency change, and vendor data exchange require role-based approval, least privilege, masking, retention, and immutable audit.
- Customer impact evidence shared with field/vendor/partner channels must be minimized to required purpose and tenant boundaries.
- Regulatory outage evidence must include remediation decisions, restoration timing, communication dependencies, and validation proof.

## Observability And Operations

- Dashboards must show remediation volume by path, queue age, automation success/failure, dispatch age, vendor SLA age, safety-block rate, restoration validation failures, and duplicate dispatch prevention.
- Alerts must detect stuck tasks, failed automation, rejected work orders, vendor update breaches, unsafe override attempts, and missing closure evidence.
- Runbooks must cover automation rollback, emergency change handoff, field dispatch rejection, vendor escalation, restoration failed validation, and duplicate remediation cleanup.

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

This refinement converts the feature review material for Remediation And Dispatch into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Remediation And Dispatch workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit remediation and dispatch state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around remediation-and-dispatch using TMF697, TMF701, TMF640, TMF724, TMF621. Command APIs for Remediation And Dispatch should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Remediation And Dispatch should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Remediation And Dispatch should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the lifecycle... Extension API is required for remediation recommendation, safety eligibility, evidence pack assembly, privileged command approval, vendor escalation status, and restoration-gate policy because TMF697/TMF701 do not... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist remediation and dispatch record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Remediation And Dispatch; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Field Work owns work order execution; Remediation owns assurance priority, evidence pack, and restoration validation dependency., Workflow/Automation owns reusable process runtime; Remediation owns domain runbook eligibility and... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Remediation And Dispatch. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Remediation And Dispatch. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for remediation and dispatch record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates automation, rollback, field dispatch, vendor escalation, emergency change, and restoration-gated closure journeys.
2. Architecture owner validates TMF697/TMF701/TMF640 usage, extension APIs, event contracts, and ownership boundaries with field, activation, change, workflow, and vendor systems.
3. QA owner covers unsafe automation, duplicate dispatch, execution failure, vendor timeout, resource state change, restoration failure, and privileged audit scenarios.
4. Operations owner validates remediation queues, dashboards, runbooks, escalation timers, and evidence capture.
5. Data steward validates task taxonomy, execution reference lineage, evidence retention, and topology/resource references.
6. Compliance owner validates privileged remediation controls, customer-data minimization, legal hold, and regulatory evidence.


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
