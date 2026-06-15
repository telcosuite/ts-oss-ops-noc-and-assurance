| Field | Value |
| --- | --- |
| Feature ID | F-noc-and-assurance-001 |
| App | Noc And Assurance |
| App slug | `noc-and-assurance` |
| Module | NOC And Assurance |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Outage Impact And Proactive Communication Feature Specification


Reviewed: 2026-06-06

Suite: OSS Operations And Assurance

App: [NOC And Assurance App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `outage-impact-and-proactive-communication`

## Feature Intent

Outage Impact And Proactive Communication owns the outage impact package that converts alarm/correlation/incident evidence into confirmed or estimated customer, service, geography, site, product, SLA, regulatory, self-care, enterprise, and care guidance views, then hands approved messages and evidence to communication channels without becoming the customer or consent master.

## Assurance Objects And Decision Rights

| Assurance object or control | Decision owner | Required outcome |
| --- | --- | --- |
| Outage impact package | NOC analyst | Affected service/resource/customer/geography scope is calculated with confidence and evidence. |
| Customer-safe status | Communications manager | Message text, audience, cadence, and channel are approved for care, self-care, partner, enterprise, or regulator. |
| Enterprise impact review | Enterprise service manager | Contracted services, account hierarchy, priority contacts, and SLA exposure are visible for service review. |
| Regulatory reportability | Compliance officer | Outage threshold, geography, duration, customer count, emergency-service impact, and evidence are tracked. |
| Billing/SLA handoff | SLA manager | Breach evidence and eligible customer/service references are available for credit evaluation. |

## Personas And Jobs To Be Done

| Persona | Job to be done | Operational outcome |
| --- | --- | --- |
| NOC analyst | Build customer impact from correlated outage evidence. | NOC understands affected population and confidence before status is published. |
| Communications manager | Publish proactive outage notices and updates. | Customer-facing status is timely, approved, and consistent across channels. |
| Service desk or care agent | Advise contacting customers during an outage. | Care has accurate status, workaround, ETR, and escalation guidance. |
| Enterprise service manager | Manage enterprise customer outage reviews. | Enterprise customers receive service-specific impact, restoration status, and SLA evidence. |
| Compliance officer | Determine whether outage reporting is required. | Reportability decisions are backed by traceable evidence and retained. |

## Core Scenarios

- A fiber cut affects residential broadband customers; outage impact creates geography, service type, customer count, and self-care status.
- An enterprise VPN outage affects priority accounts; enterprise service manager receives affected service list, account hierarchy references, and SLA exposure.
- Impact is initially estimated because topology confidence is low; communication labels the outage as under investigation and prevents regulatory export until confirmed.
- Maintenance window notifications suppress planned outage contacts, but unexpected customer impact outside the approved scope triggers proactive communication.
- Restoration is partial; outage package updates affected customer counts and care guidance while incident remains open.

## Workflow

1. **Trigger:** Correlation group, incident, alarm storm, maintenance exception, performance degradation, ticket surge, or manual NOC action requests outage impact.
2. **Validation:** Outage Impact validates topology confidence, customer/account references, consent/communication policy, maintenance notice scope, tenant/region boundary, regulatory thresholds, and SLA exposure.
3. **Calculation:** Impact engine maps affected resources/services to customer/product/site/account/geography/SLA references and records confirmed or estimated confidence.
4. **Approval:** Communications manager and service owner approve customer-safe status, ETR wording, affected audience, cadence, channel, and care guidance.
5. **Publication:** Communications platform, care desktop, self-care, partner portal, enterprise service management, and regulatory evidence store receive approved updates.
6. **Closure:** Outage package closes after restoration evidence, final affected counts, communication summary, SLA/compliance handoff, and RCA/problem links are complete.

## Acceptance Criteria

1. Given a correlation group has confirmed affected services, when outage impact is calculated, then the package stores affected resources, services, products, customers, accounts, sites, geography, SLA exposure, and calculation confidence.
2. Given customer impact is estimated, when communication is approved, then the status clearly indicates investigation state and prevents confirmed-count export to regulatory or billing/SLA consumers.
3. Given customer consent or communication preference restricts proactive notices, when publication is requested, then the package uses Customer 360 consent references and records skipped or alternate channels.
4. Given an enterprise service is affected, when enterprise impact is viewed, then account hierarchy, contracted service references, priority contacts, SLA exposure, and update cadence are available to authorized enterprise roles.
5. Given a planned maintenance notice exists, when outage impact overlaps the approved window, then the package links maintenance notice and suppresses duplicate unplanned notifications only within approved scope.
6. Given an outage crosses regulatory thresholds, when compliance review runs, then reportability state, evidence, policy version, and due time are recorded.
7. Given restoration is partial, when impact recalculates, then affected counts, geography, customer-safe status, ETR, and care guidance are updated without closing the incident prematurely.
8. Given communication delivery fails, when the platform reports failure, then the outage package stores delivery failure, retries or alternate route, and communication owner.

## Negative Scenarios

Negative scenarios for this feature include permission denial, missing source data, stale dependency state, policy failure, duplicate or replayed request, downstream timeout, reconciliation mismatch, and any feature-specific negative scenario additions listed in the suite gap-review closure addendum.

## Edge Cases

| Scenario | Required handling |
| --- | --- |
| Topology overstates customer impact | Recalculate with confirmed evidence, correct projections, notify consumers, and preserve prior calculation audit. |
| Customer opted out of non-essential notifications | Respect consent and emergency/regulatory exceptions from Customer 360 policy. |
| VIP or protected customer impacted | Mask identity in broad views and route restricted notifications to authorized enterprise/service owner roles. |
| ETR changes frequently | Version every ETR update, show confidence, and prevent stale status in care/self-care channels. |
| Outage spans tenants or regions | Separate impact packages by tenant/region policy and consolidate only through governed reporting. |
| Communication sent in error | Record correction, notify channels, preserve audit, and create compliance review task where required. |

## Suite Gap Review Closure Addendum

Source review: [04 Oss Operations Assurance Gap Review](../../../../suite-gap-reviews/04-oss-operations-assurance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Critical | Customer/service impact confidence model for incidents and outages. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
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

Related TMF APIs: [TMF642 Alarm Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF638 Service Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639 Resource Inventory](../../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF681 Communication](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF629 Customer Management](../../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF621 Trouble Ticket](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket).

- TMF681 covers communication requests and references; customer/contact/consent records remain mastered by Customer And Party 360 through TMF629 and related customer APIs.
- Outage events must include `outageImpactCalculated`, `outageImpactConfirmed`, `outageStatusApproved`, `outageNoticeRequested`, `outageNoticeFailed`, `outageImpactUpdated`, `outageRestored`, and `outageEvidenceExported`.
- Extension API is required for outage impact package lifecycle, customer-safe status projection, ETR confidence, regulatory threshold state, and bulk outage ticket linking because no single TMF API defines this assurance package.
- Data must store incident/correlation/alarm references, topology snapshot, affected entity lists, confidence, communication versions, consent references, regulatory state, SLA exposure, delivery evidence, and closure evidence.

## Integrations And Handoffs

- Inventory And Topology supplies service/resource/product/site relationships and confidence metadata.
- Customer And Party 360 supplies customer/account/contact/consent references and remains the customer data master.
- Communications platform sends notices and returns delivery evidence through TMF681-aligned communication references.
- Self-care, care desktop, partner portal, enterprise service management, SLA, billing credit, regulatory, and data platform consume governed outage projections.
- Change/Maintenance supplies planned notice context and receives unexpected outage feedback from maintenance exceptions.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- Outage impact calculation must handle large customer fan-out, repeated recalculation, consent filtering, and communication bursts during regional incidents.
- Customer-safe status publication must meet proactive notification latency targets and avoid stale ETR propagation.
- Impact package search/export must remain available during topology, customer, communication, and event-platform degradation.
- Outage views must support localization, accessibility, time-zone correct ETR, and role-specific masking.

## Security, Privacy, And Compliance

- Outage packages must enforce purpose limitation, consent policy, tenant isolation, protected customer masking, legal hold, and export controls.
- Regulatory evidence must preserve calculation method, impact threshold, policy version, communication history, restoration evidence, and audit decisions.
- Customer-facing status must avoid restricted topology, security, lawful intercept, partner, or vendor-confidential details.

## Observability And Operations

- Dashboards must show active outages, affected customer/service counts, confidence, communication status, ETR age, regulatory thresholds, delivery failures, self-care traffic, and ticket deflection.
- Alerts must detect stale outage status, failed communication delivery, missing consent projection, customer-count recalculation failure, and regulatory deadline risk.
- Runbooks must cover estimated impact, communication approval, ETR correction, consent failure, delivery retry, regulatory review, and mistaken notice correction.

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

This refinement converts the feature review material for Outage Impact And Proactive Communication into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat NOC And Assurance App as the owning application for this feature within Suite OSS Operations And Assurance and schema `noc_assurance`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Outage Impact And Proactive Communication workbench for authorized operational, product, compliance, and support personas. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit outage impact and proactive communication state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around outage-impact-and-proactive-communication using TMF642, TMF638, TMF639, TMF681, TMF629, TMF621. Command APIs for Outage Impact And Proactive Communication should cover create/initiate, validate, update, approve/reject, hold/release, retry, correct, cancel or compensate, and close where those states apply. Query APIs for Outage Impact And Proactive Communication should cover search, detail, timeline, related entities, dependency status, work queue, metrics, and audit/evidence retrieval. Domain events for Outage Impact And Proactive Communication should cover created, validated, blocked, approved, rejected, updated, exception raised, exception resolved, completed, corrected, and reconciliation failed... Extension API is required for outage impact package lifecycle, customer-safe status projection, ETR confidence, regulatory threshold state, and bulk outage ticket linking because no single TMF API defines this assurance... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist outage impact and proactive communication record inside `noc_assurance` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. NOC And Assurance App owns the app-local lifecycle and evidence records for Outage Impact And Proactive Communication; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with Inventory And Topology supplies service/resource/product/site relationships and confidence metadata., Customer And Party 360 supplies customer/account/contact/consent references and remains the customer data master... only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Outage Impact And Proactive Communication. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Outage Impact And Proactive Communication. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - alarm normalization, correlation, service and customer impact, incident/problem/ticket control, diagnostics, and remediation dispatch. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat NOC And Assurance App as the lifecycle owner for outage impact and proactive communication record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner validates residential outage, enterprise outage, planned maintenance overlap, partial restoration, and proactive communication journeys.
2. Architecture owner validates TMF681/TMF642/TMF638/TMF639 usage, extension APIs, event contracts, and boundaries with Customer 360, self-care, SLA, and communications.
3. QA owner covers estimated impact, consent filtering, VIP masking, ETR versioning, delivery failure, regulatory threshold, and partial restoration scenarios.
4. Operations owner validates dashboards, communication runbooks, approval queues, stale-status alerts, and shift-handover evidence.
5. Data steward validates impact calculation lineage, topology/customer reference confidence, communication versioning, and retention class.
6. Compliance owner validates regulatory evidence, consent/purpose controls, legal hold, correction notices, and export controls.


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
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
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
