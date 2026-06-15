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

- AC1 (AC-c250971d): Given a care agent creates a repair ticket for an active service, when the ticket is submitted, then a TMF621 ticket is created with customer, product/service/resource reference, category, priority, channel, and correlation ID.
- AC2 (AC-43416ce9): Given a ticket matches an active incident or outage package, when triage runs, then the ticket links to the incident and receives customer-safe status without duplicating incident ownership.
- AC3 (AC-55a861cb): Given a partner submits a ticket with external reference, when the reference is valid, then the ticket stores partner ID, external ticket ID, affected service, SLA timer, and allowed partner-visible status.
- AC4 (AC-4f923109): Given self-care diagnostics fail, when ticket creation is requested, then diagnostic request/result evidence is attached and the ticket category reflects the failed test.
- AC5 (AC-9ea3fbd3): Given a duplicate ticket exists for the same customer and service, when a new ticket is submitted, then the app recommends link, merge, or child ticket with preserved channel history.
- AC6 (AC-a42bb2e8): Given a field work order resolves the issue, when closure is attempted, then ticket closure requires field evidence, resolution code, customer communication, and post-repair diagnostic result where configured.
- AC7 (AC-405b8ec4): Given ticket timers breach entitlement, when response or repair target is missed, then SLA manager and service owner receive breach evidence and the ticket records timer reason.
- AC8 (AC-73872cc3): Given a ticket is reopened, when the customer reports repeat failure, then the ticket retains prior resolution evidence and recalculates ownership, priority, and timers according to policy.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
