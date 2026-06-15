| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Service Problem Management Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `service-problem-management`

## Feature Intent

Service Problem Management owns the service problem lifecycle that aggregates recurring incidents, persistent alarms, customer trouble tickets, performance degradations, diagnostic failures, failed changes, known errors, and RCA findings into a controlled problem investigation, workaround, fix plan, and closure record.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Service problem record | Service assurance engineer | Problem scope, symptom pattern, affected services, priority, owner, workaround, fix plan, and lifecycle state are accountable. |
| Known error link | Network domain SME | Reusable known error is accepted, rejected, or updated with diagnostic and remediation evidence. |
| Workaround decision | Service owner | Customer-safe workaround or operational mitigation is approved for care, NOC, field, and enterprise users. |
| Problem backlog priority | Service owner | Problem priority reflects recurrence, customer impact, SLA exposure, regulatory risk, and plan-to-build feedback. |
| RCA and permanent fix handoff | Incident commander | RCA evidence creates change, design, capacity, vendor, or automation backlog without making another app lose ownership. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| Service assurance engineer | Investigate recurring or unresolved service degradation. | Related incidents, alarms, tickets, diagnostics, and performance symptoms are controlled under one problem record. |
| Network domain SME | Confirm root cause and permanent fix options. | Problem evidence supports known-error reuse, change request, capacity action, or vendor escalation. |
| Service desk or care agent | Use approved workaround and status for repeat contacts. | Customer handling is consistent and linked to the problem without care owning the problem lifecycle. |
| SLA manager | Assess whether recurring degradation contributes to SLA breach evidence. | Problem timeline and impact support commercial feedback and credit evaluation. |
| Data steward | Correct missing or wrong service/resource relationships found during problem investigation. | Inventory/topology and performance data quality issues are routed to their owners with evidence. |

## Core Scenarios

- Repeated incidents on the same enterprise Ethernet service create a service problem with alarm, ticket, performance, and diagnostic evidence.
- A known vendor defect causes repeated CPE resets; problem management links a known error, approved workaround, and vendor fix plan.
- RCA from a major incident reveals insufficient capacity; the service problem hands capacity feedback to planning while retaining assurance evidence.
- A failed maintenance change causes recurring degradation; problem management links change evidence and requests rollback or permanent remediation.
- Customer complaints continue after incident closure; problem management reopens investigation with care tickets and QoE evidence.

## Workflow

1. **Trigger:** Incident closure, recurring alarm pattern, ticket cluster, quality degradation, failed diagnostic, RCA action, known-error match, or manual service assurance action opens a service problem.
2. **Validation:** Service Problem validates duplicate open problems, service/resource references, recurring pattern evidence, tenant boundary, customer impact, and whether an active incident remains the controlling record.
3. **Investigation:** Service assurance engineer links incidents, alarms, tickets, tests, changes, performance data, topology snapshot, known errors, and customer impact evidence.
4. **Decision:** Domain SME and service owner select workaround, permanent fix plan, vendor escalation, emergency change, capacity/design action, or close as no fault found with reason.
5. **Handoff:** Problem Management creates or updates change, field, automation, design, capacity, vendor, care guidance, SLA evidence, and knowledge/known-error records through APIs/events.
6. **Closure:** Service assurance engineer closes the problem only after workaround, permanent fix, customer impact, SLA evidence, and post-fix validation controls are satisfied.

## Acceptance Criteria

1. Given repeated incidents share service, resource, symptom, and time-window evidence, when the recurrence threshold is met, then a TMF656 service problem is recommended with linked incidents and confidence rationale.
2. Given a known error matches problem symptoms, when the domain SME accepts the match, then the problem links the known error, approved workaround, evidence, and customer-safe care note.
3. Given a problem requires permanent fix through change, when a change request is created, then the problem stores change reference, expected fix window, risk, rollback dependency, and post-change validation plan.
4. Given a problem impacts SLA-bearing services, when impact is confirmed, then SLA manager receives problem timeline, affected service list, and evidence references for SLA evaluation.
5. Given a workaround is published to care, when problem status changes, then the care guidance is versioned and expired or updated through approved communication routes.
6. Given topology or inventory data is wrong, when investigation identifies the issue, then the problem creates a data quality handoff and marks affected impact calculations as degraded.
7. Given a problem is closed, when related incidents or tickets remain open, then closure is blocked or requires explicit exception approval with customer and operations evidence.
8. Given a problem is reclassified as no fault found, when closure occurs, then diagnostics, correlation evidence, customer impact rationale, and approver are retained.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Problem duplicates active incident | Link the problem candidate to the incident and defer problem ownership until incident control permits investigation. |
| Known error misapplied | Allow domain SME rejection, remove care guidance, notify linked tickets/incidents, and preserve decision audit. |
| Vendor owns root cause | Track vendor escalation and evidence while NOC retains problem lifecycle and customer impact context. |
| Capacity-driven degradation | Hand capacity forecast or build feedback to planning while preserving SLA and customer impact evidence in the problem. |
| Customer impact cannot be confirmed | Mark problem impact as suspected and restrict SLA/regulatory export until evidence is confirmed. |
| Legal hold on incident evidence | Prevent deletion or masking of problem-linked evidence and expose retention status to compliance users. |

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

Related TMF APIs: [TMF656 Service Problem Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement), [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF653 Service Test Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication).

- TMF656 covers service problem create, update, query, lifecycle transition, related entity, priority, category, note, and notification behavior.
- Problem events must include `serviceProblemCreated`, `serviceProblemLinked`, `knownErrorMatched`, `workaroundPublished`, `fixPlanUpdated`, `serviceProblemResolved`, `serviceProblemReopened`, and `problemEvidenceUpdated`.
- Extension API is required for recurrence detection, RCA action tracking, known-error match confidence, workaround publication control, and plan-to-build feedback because TMF656 does not define those assurance controls.
- Data must store recurrence rules, symptom taxonomy, related incident/ticket/alarm/test/change references, known-error links, workaround text/version, permanent fix plan, affected service/customer evidence, and closure decision.

## Integrations And Handoffs

- Incident Management supplies resolved or recurring incidents and consumes problem status for reopen or RCA actions.
- Knowledge And Known Error supplies reusable known errors, troubleshooting steps, and approved workarounds.
- Change Operations, Field Work, Fulfillment/Activation, Workflow/Automation, and vendor systems receive fix-plan or rollback actions while the problem record keeps evidence.
- Performance, Quality, And SLA receives recurring degradation evidence and returns service quality or SLA breach context.
- Capacity planning, network design, inventory data stewardship, and service design receive plan-to-build or data-correction feedback with problem evidence.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Problem search and relationship views must handle high fan-in from incidents, tickets, alarms, diagnostics, and performance data without delaying incident response.
- Recurrence detection must operate on near-real-time events and batch history with transparent rule version and false-positive tracking.
- Problem lifecycle APIs must support long-running investigations, attachment evidence, legal hold, and high-volume linked entities.
- Care guidance updates must publish within customer communication targets and preserve version history.

## Security, Privacy, And Compliance

- Problem records must mask customer identifiers, enterprise contract details, vendor confidential data, and security-sensitive topology by role and purpose.
- RCA evidence, workaround approvals, permanent fix decisions, and SLA/regulatory exports must preserve immutable audit history and retention status.
- Legal hold must prevent evidence deletion across linked incidents, tickets, diagnostics, documents, and communications.

## Observability And Operations

- Dashboards must show open problems by domain, recurrence rate, customer impact, SLA exposure, known-error use, workaround age, fix-plan age, and reopened problem count.
- Alerts must fire for stale problem ownership, expired workaround, blocked fix plan, unresolved vendor escalation, and recurrence after claimed fix.
- Runbooks must cover known-error publication, problem-to-change handoff, capacity feedback, legal hold, and closure exception review.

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

This refinement converts the feature review material for Service Problem Management into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Service Problem Management workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit service problem management state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around service-problem-management using TMF656, TMF724, TMF642, TMF621, TMF653, TMF681. Command APIs for Service Problem Management should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Service Problem Management should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Service Problem Management should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for recurrence detection, RCA action tracking, known-error match confidence, workaround publication control, and plan-to-build feedback because TMF656 does not define those assurance controls. Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist service problem management record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Service Problem Management; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Incident Management supplies resolved or recurring incidents and consumes problem status for reopen or RCA actions., Knowledge And Known Error supplies reusable known errors, troubleshooting steps, and approved workarounds... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Service Problem Management. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Service Problem Management. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for service problem management record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates recurring incident, known-error, workaround, RCA, capacity feedback, and care-guidance journeys.
2. Architecture owner validates TMF656 alignment, extension APIs, event contracts, and handoff boundaries with incident, change, knowledge, SLA, and planning apps.
3. QA owner covers duplicate problem, false recurrence, known-error rejection, workaround expiry, SLA impact, data-quality handoff, and legal hold.
4. Operations owner validates dashboards, recurrence thresholds, runbooks, queues, and problem review cadence.
5. Data steward validates symptom taxonomy, relationship lineage, affected service/customer evidence, and data correction workflow.
6. Compliance owner validates RCA retention, customer-safe guidance, vendor evidence handling, and audit export.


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
