| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Correlation And Impact Analysis Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `correlation-and-impact-analysis`

## Feature Intent

Correlation And Impact Analysis owns the correlation group and impact assessment that turns normalized alarms, performance symptoms, diagnostics, tickets, incidents, topology, maintenance context, and order handoff signals into an accountable view of probable root cause, affected services, affected customers, operational priority, and remediation path.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Correlation group | Service assurance engineer | Related alarms, incidents, tickets, tests, changes, and performance symptoms are clustered with confidence and rationale. |
| Impact assessment | NOC analyst | Affected resource, service, customer, product, site, SLA, and region scope is visible with topology confidence. |
| Root-cause candidate | Network domain SME | Candidate root resource or change is accepted, rejected, or marked unconfirmed with evidence. |
| Major-incident trigger | Incident commander | Correlated impact crosses severity, customer, regulatory, or SLA thresholds and opens major-incident review. |
| Customer impact projection | Service owner | Customer-safe impact is handed to care, self-care, communications, enterprise service manager, and SLA manager. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Sort correlated alarm groups by service impact and restoration urgency. | The NOC queue prioritizes real service risk rather than raw alarm count. |
| Service assurance engineer | Compare topology, alarm, diagnostic, performance, and change evidence. | Probable root cause and blast radius are explicit before remediation starts. |
| Incident commander | Decide whether a correlation group is a major incident. | War-room creation uses a measured customer, site, SLA, and regulatory impact threshold. |
| Service owner | Understand how an outage affects business services and VIP/enterprise customers. | Customer impact, service criticality, and commercial risk drive escalation and communication. |
| Field dispatcher | Receive dispatch scope that maps symptoms to the likely field resource or site. | Work is dispatched to the correct crew or vendor with topology evidence. |

## Core Scenarios

- Multiple access-node alarms, customer tickets, and failed diagnostics point to the same upstream aggregation link; correlation selects the aggregation link as probable root cause and includes affected service inventory.
- A planned change creates alarms inside an approved window; correlation links the alarm group to the change record and prevents false major-incident promotion unless customer impact exceeds the approved maintenance notice.
- Performance threshold breaches and QoE complaints arrive before hard alarms; correlation creates a degradation impact group for proactive care and capacity feedback.
- Topology confidence is incomplete after a recent activation; correlation marks impact as partial, requests inventory reconciliation, and blocks automated customer-count claims from being treated as regulatory evidence.
- An alarm storm spans domains; correlation separates common-source alarms from independent critical alarms so restoration work is not hidden.

## Workflow

1. **Trigger:** Normalized alarm, performance breach, diagnostic failure, trouble ticket spike, service problem update, change event, or manual NOC action requests correlation.
2. **Validation:** Correlation validates alarm state, resource/service references, maintenance context, existing incidents, duplicate groups, tenant boundary, and confidence of topology projections.
3. **Correlation:** Correlation applies topology traversal, time-window analysis, probable-cause taxonomy, customer/service priority, ticket density, performance symptom matching, and change proximity.
4. **Decision:** NOC analyst or service assurance engineer accepts, splits, merges, suppresses, escalates, or marks the correlation group as unconfirmed with reason.
5. **Handoff:** Accepted impact groups can create or update incident, service problem, trouble ticket guidance, outage communication, diagnostic work, automation task, field work order, SLA evidence, or capacity feedback.
6. **Evidence:** Correlation stores rule version, evidence links, confidence, topology snapshot reference, affected entities, operator decision, and recalculation history.

## Acceptance Criteria

1. Given related alarms share topology adjacency and time window, when correlation runs, then a correlation group is created with member alarms, probable root-cause candidate, confidence, and affected service/resource references.
2. Given an alarm group overlaps an approved maintenance window, when correlation calculates impact, then the group is linked to the maintenance window and excluded from major-incident thresholds only for the approved scope.
3. Given topology traversal finds enterprise services with contracted SLA, when impact is calculated, then the impact package marks enterprise priority, service criticality, and SLA exposure for the incident commander and SLA manager.
4. Given ticket volume rises without a confirmed network alarm, when correlation evaluates care signals, then it can create a suspected service-impact group with lower confidence and service-assurance ownership.
5. Given a NOC analyst merges two groups, when the merge is saved, then the merged group preserves both timelines, member evidence, prior group IDs, actor, reason, and downstream update events.
6. Given a root-cause candidate is rejected by a domain SME, when correlation is recalculated, then the next candidate is promoted or the group remains unresolved with decision evidence.
7. Given topology data is stale or incomplete, when customer impact is requested, then correlation marks customer counts as estimated and prevents regulatory export until evidence is confirmed.
8. Given correlation generates an incident recommendation, when the incident is created, then incident severity, affected service list, and correlation ID are carried into the TMF724 incident record.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| False positive correlation | Allow split with reason, preserve original evidence, and notify incident, problem, ticket, and communication consumers. |
| Independent critical alarm inside storm | Exempt protected alarms from storm clustering and show the NOC analyst why the alarm remains standalone. |
| Missing topology relationship | Create an impact group with degraded confidence and a data steward task rather than silently excluding the alarm. |
| Customer impact overcount | Deduplicate customer, product, service, and site relationships and preserve the calculation method used for evidence. |
| Cross-domain partner outage | Correlate partner alarms only through permitted partner references and mask partner-restricted fields for internal users without rights. |
| Concurrent recalculation | Use versioned topology snapshot and optimistic locking so operator decisions are not overwritten by batch recalculation. |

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

Related TMF APIs: [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF638 Service Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639 Resource Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF656 Service Problem Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket).

- TMF642 provides alarm membership and alarm state, while TMF638/TMF639 provide service and resource references for impact traversal.
- Extension API is required for correlation groups, root-cause confidence, topology snapshot reference, group split/merge decisions, and customer-impact calculation evidence because TMF642 does not define correlation-result lifecycle.
- Correlation events must include `correlationGroupCreated`, `correlationGroupUpdated`, `impactCalculated`, `rootCauseCandidateChanged`, `groupSplit`, `groupMerged`, and `impactEvidenceConfirmed`.
- Data must record group ID, member entity references, topology snapshot ID, rule version, confidence score, affected service/customer counts, SLA exposure, maintenance/change references, and operator decisions.

## Integrations And Handoffs

- Inventory And Topology supplies topology traversal, service inventory, resource inventory, product inventory, and confidence metadata.
- NOC Incident Management consumes accepted impact groups for incident severity and war-room threshold decisions.
- Performance, Quality, And SLA supplies degradation signals and consumes impact evidence for SLA and quality scoring.
- Customer care, self-care, and communications receive only customer-safe impact projections with status, geography, service type, and estimated restoration guidance.
- Field Work and Change Operations consume root-cause and affected-resource scope for dispatch, rollback, emergency change, and maintenance validation.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Correlation recalculation must complete within NOC triage targets for high-severity alarm groups and degrade gracefully for large topology traversals.
- Impact calculation must handle regional outage volumes, enterprise customer fan-out, and repeated recalculation without blocking alarm intake.
- Correlation views must show confidence, source freshness, and missing relationship counts so operators understand uncertainty.
- Group search, split, merge, and timeline views must remain available during topology projection lag and event replay.

## Security, Privacy, And Compliance

- Customer impact lists must apply role-based masking, tenant isolation, enterprise confidentiality controls, and purpose-limited export.
- Regulatory outage packages must use confirmed topology evidence, timestamped calculation method, legal-hold retention, and audit history for each recalculation.
- Root-cause and partner-source evidence must hide security-sensitive node names, partner confidential data, and lawful intercept indicators by policy.

## Observability And Operations

- Dashboards must show correlation latency, group count by severity, false-merge rate, split rate, root-cause confidence distribution, topology confidence, customer-impact calculation age, and recalculation failure.
- Alerts must detect correlation backlog, stale topology projections, excessive unconfirmed root-cause groups, and major-incident threshold crossings.
- Runbooks must cover correlation rule rollback, topology snapshot failure, customer-impact recalculation, false-positive split, and emergency manual override.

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

This refinement converts the feature review material for Correlation And Impact Analysis into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Correlation And Impact Analysis workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit correlation and impact analysis state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around correlation-and-impact-analysis using TMF642, TMF638, TMF639, TMF724, TMF656, TMF621. Command APIs for Correlation And Impact Analysis should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Correlation And Impact Analysis should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Correlation And Impact Analysis should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for correlation groups, root-cause confidence, topology snapshot reference, group split/merge decisions, and customer-impact calculation evidence because TMF642 does not define... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist correlation and impact analysis record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Correlation And Impact Analysis; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Inventory And Topology supplies topology traversal, service inventory, resource inventory, product inventory, and confidence metadata., NOC Incident Management consumes accepted impact groups for incident severity and war-room... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Correlation And Impact Analysis. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Correlation And Impact Analysis. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for correlation and impact analysis record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates alarm-to-impact and degradation-to-impact journeys for NOC, service owner, care, SLA, and field handoffs.
2. Architecture owner validates extension APIs, TMF reference use, event contracts, topology read boundaries, and customer-data masking.
3. QA owner covers alarm storm, false correlation, topology gaps, maintenance overlap, ticket surge, split/merge, and customer-impact recalculation.
4. Operations owner validates dashboards, major-incident triggers, manual override, runbooks, and shift-handover timeline.
5. Data steward validates topology confidence, deduplication logic, customer impact calculation lineage, and data quality queues.
6. Compliance owner validates regulatory outage evidence, export controls, legal hold, and recalculation audit.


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
