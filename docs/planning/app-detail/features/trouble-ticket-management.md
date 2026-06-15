| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Trouble Ticket Management Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `trouble-ticket-management`

## Feature Intent

Trouble Ticket Management owns the operational trouble ticket lifecycle for customer, partner, internal, field, and care-originated repair demand, linking each ticket to affected product, service, resource, incident, service problem, diagnostic result, communication, and resolution evidence.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Trouble ticket | Service desk or care agent | Ticket is created, categorized, prioritized, assigned, updated, resolved, reopened, or cancelled with customer-safe status. |
| Operational ticket state | NOC analyst | Ticket is linked to incident, alarm, service problem, diagnostic, or field remediation when network/service assurance is involved. |
| Customer communication note | Communications manager | Ticket status and resolution text are safe for customer, partner, enterprise, and self-care channels. |
| SLA or care timer | SLA manager | Ticket response and repair timers are tracked against entitlement and evidence is available for credits or service review. |
| Document and evidence attachment | Compliance officer | Customer-provided, field, diagnostic, and resolution documents are retained, masked, and legally holdable. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| Service desk or care agent | Create and update repair tickets from customer contacts. | Customer issue is tracked against the operational assurance lifecycle rather than an isolated care note. |
| NOC analyst | Link ticket demand to known incidents, problems, alarms, or diagnostics. | The NOC sees ticket pressure and customer context during triage. |
| Enterprise service manager | Track enterprise service tickets and review status with the customer. | Enterprise reporting references ticket aging, service impact, and resolution evidence. |
| Field dispatcher | Receive repair dispatch request from ticket triage. | Field work is linked to ticket priority, access notes, affected service, and customer appointment context. |
| Compliance officer | Audit ticket handling, customer communications, evidence, and privacy controls. | Ticket timeline supports dispute, complaint, SLA, and regulatory review. |

## Core Scenarios

- A care agent creates a customer repair ticket for broadband outage and the ticket links automatically to a known incident and outage communication package.
- A partner portal submits a wholesale trouble ticket with circuit ID; the ticket validates service/resource references and masks partner-confidential fields.
- A self-care diagnostic failure opens a trouble ticket with test evidence and customer-safe status.
- A ticket is resolved after field repair; closure requires field evidence, diagnostic pass, and customer communication record.
- A customer disputes repair handling; ticket timeline, communication, documents, and incident/problem links are exported for complaint or regulatory review.

## Workflow

1. **Trigger:** Care channel, self-care, partner portal, enterprise service desk, NOC analyst, field team, automation, or API consumer creates or updates a trouble ticket.
2. **Validation:** Ticket Management validates customer/account context, product/service/resource reference, entitlement, duplicate tickets, tenant boundary, privacy rights, priority, and channel permissions.
3. **Triage:** Care agent or NOC analyst categorizes issue, sets priority, links incident/problem/alarm/test/change/order/field work, and assigns owner or queue.
4. **Resolution:** Ticket owner coordinates diagnostics, outage status, dispatch, workaround, communication, SLA review, or problem handoff.
5. **Closure:** Ticket closure requires resolution code, customer-safe explanation, linked evidence, communication outcome, SLA/timer outcome, and reopen rules.
6. **Exception:** Invalid customer references, duplicate tickets, entitlement mismatch, external partner outage, or privacy restriction create actionable exception queues.

## Acceptance Criteria

1. Given a care agent creates a repair ticket for an active service, when the ticket is submitted, then a TMF621 ticket is created with customer, product/service/resource reference, category, priority, channel, and correlation ID.
2. Given a ticket matches an active incident or outage package, when triage runs, then the ticket links to the incident and receives customer-safe status without duplicating incident ownership.
3. Given a partner submits a ticket with external reference, when the reference is valid, then the ticket stores partner ID, external ticket ID, affected service, SLA timer, and allowed partner-visible status.
4. Given self-care diagnostics fail, when ticket creation is requested, then diagnostic request/result evidence is attached and the ticket category reflects the failed test.
5. Given a duplicate ticket exists for the same customer and service, when a new ticket is submitted, then the app recommends link, merge, or child ticket with preserved channel history.
6. Given a field work order resolves the issue, when closure is attempted, then ticket closure requires field evidence, resolution code, customer communication, and post-repair diagnostic result where configured.
7. Given ticket timers breach entitlement, when response or repair target is missed, then SLA manager and service owner receive breach evidence and the ticket records timer reason.
8. Given a ticket is reopened, when the customer reports repeat failure, then the ticket retains prior resolution evidence and recalculates ownership, priority, and timers according to policy.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Unknown customer or service | Reject or hold the ticket in verification queue and avoid creating unlinked operational repair work. |
| Customer care case versus trouble ticket ambiguity | Keep complaint/care case ownership in Customer 360 and link the operational trouble ticket only when assurance action is required. |
| Partner ticket visibility conflict | Mask internal incident, topology, and customer data while exposing permitted partner status and evidence. |
| Legal hold or privacy request | Prevent evidence deletion and route masking/deletion decisions through privacy and compliance controls. |
| Ticket closed while incident remains open | Block closure or require customer-safe dependent-incident explanation and resolution reason. |
| Bulk ticket surge during outage | Link tickets to the outage package, suppress duplicate manual effort, and preserve individual customer SLA evidence. |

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

Related TMF APIs: [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF667 Document](../../../../../references/tmforum-open-apis/openapi-specs/TMF667_Document), [TMF653 Service Test Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF724 Incident Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement), [TMF656 Service Problem Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement).

- TMF621 covers ticket create, update, query, lifecycle transition, priority, severity, related entity, note, attachment, and notification behavior.
- TMF681 and TMF667 cover customer communication references and ticket document metadata; the ticket stores operational links and not customer master data.
- Ticket events must include `troubleTicketCreated`, `troubleTicketUpdated`, `troubleTicketLinked`, `troubleTicketAssigned`, `troubleTicketTimerBreached`, `troubleTicketResolved`, `troubleTicketClosed`, and `troubleTicketReopened`.
- Extension API is required for duplicate-ticket clustering, customer-safe outage status, timer entitlement evidence, bulk outage ticket linking, and partner visibility policy because TMF621 does not define those assurance controls.

## Integrations And Handoffs

- Customer And Party 360 supplies customer/account/contact/consent context and owns complaints/care cases; Trouble Ticket Management owns operational ticket state.
- Customer self-care, partner portal, care desktop, and enterprise service management create or view tickets through the ticket API and governed projections.
- Incident, service problem, outage communication, diagnostics, field work, SLA, billing credit, and document services consume ticket events and return evidence references.
- Communications platform sends ticket notices while Trouble Ticket Management stores communication references and customer-safe text.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Ticket APIs and queues must handle outage-driven bulk ticket creation, self-care retry traffic, and partner API bursts without delaying NOC incident updates.
- Ticket search must support high-volume customer, circuit, external reference, incident, problem, SLA, and partner filters with role-aware masking.
- Ticket lifecycle updates must support idempotency, optimistic locking, async notification, and eventual consistency with care and partner channels.
- Ticket UI must support localization, accessibility, channel-specific status text, and time-zone correct SLA timers.

## Security, Privacy, And Compliance

- Trouble tickets must enforce customer-data masking, consent-aware communication, tenant isolation, partner data segregation, attachment malware scanning, retention policy, and legal hold.
- Privileged actions such as force close, merge, SLA override, attachment removal, and partner-visible status override require approval reason and immutable audit.
- Ticket evidence must support complaint, dispute, SLA credit, and regulatory review without exposing raw restricted network topology to customer channels.

## Observability And Operations

- Dashboards must show ticket volume, ticket surge by incident/outage, queue age, timer breaches, reopen rate, duplicate rate, field handoff age, partner API failures, and communication delivery failures.
- Alerts must detect ticket API errors, notification backlog, duplicate surge, SLA timer calculation failure, and stuck ticket states.
- Runbooks must cover bulk outage linking, duplicate merge, partner API outage, privacy/legal hold, timer override, and ticket reopen handling.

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

This refinement converts the feature review material for Trouble Ticket Management into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Trouble Ticket Management workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit trouble ticket management state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around trouble-ticket-management using TMF621, TMF681, TMF667, TMF653, TMF724, TMF656. Command APIs for Trouble Ticket Management should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Trouble Ticket Management should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Trouble Ticket Management should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed where the... Extension API is required for duplicate-ticket clustering, customer-safe outage status, timer entitlement evidence, bulk outage ticket linking, and partner visibility policy because TMF621 does not define those... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist trouble ticket management record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Trouble Ticket Management; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Customer And Party 360 supplies customer/account/contact/consent context and owns complaints/care cases; Trouble Ticket Management owns operational ticket state., Customer self-care, partner portal, care desktop, and enterprise... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Trouble Ticket Management. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Trouble Ticket Management. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for trouble ticket management record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates care, self-care, partner, enterprise, incident-linked, and field-linked ticket journeys.
2. Architecture owner validates TMF621/TMF681/TMF667 alignment, extension APIs, event contracts, and boundaries with Customer 360, incident, field, SLA, and billing apps.
3. QA owner covers duplicate, outage surge, partner visibility, diagnostic creation, field closure, timer breach, reopen, and legal hold scenarios.
4. Operations owner validates ticket queues, dashboards, escalation routing, communication failure handling, and runbooks.
5. Data steward validates customer/service/resource references, external IDs, timer evidence, ticket taxonomy, and retention classes.
6. Compliance owner validates privacy controls, communication consent, attachment handling, audit export, and regulatory evidence.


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
- Bulk path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
