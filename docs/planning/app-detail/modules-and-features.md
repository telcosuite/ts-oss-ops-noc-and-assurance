# NOC And Assurance App Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [noc-and-assurance.md](../noc-and-assurance.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns alarm lifecycle, incident records, service problem records, trouble ticket operational state, diagnostic requests/results, remediation tasks, and NOC operational timelines.

## First Release Context

Deliver alarm intake, correlation, incident, trouble ticket, service problem, service test hooks, and remediation work queues. Add advanced closed-loop automation and AI root-cause analysis after inventory/topology quality is dependable.

## Module 1: Alarm Intake And Normalization

Anchor: `alarm-intake-and-normalization`

### Capability Intent

Ingest alarms, normalize severity/category/source/probable cause/resource/time, deduplicate, suppress, enrich, lifecycle-manage, and show real-time alarm views.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Ingest alarms.
- Normalize severity/category/source/probable cause/resource/time.
- Lifecycle-manage.
- And show real-time alarm views.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for alarm intake and normalization records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate alarm intake and normalization changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for alarm intake and normalization work. |
| API and event behavior | Expose command, query, and event contracts for alarm intake and normalization so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Alarm Intake And Normalization | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate alarm intake and normalization state available through APIs |
| Handle Alarm Intake And Normalization exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Alarm Intake And Normalization performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF642](../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Correlation And Impact Analysis

Anchor: `correlation-and-impact-analysis`

### Capability Intent

Correlate alarms across resources, services, sites, regions, customers, orders, and incidents. Identify root-cause candidates and prioritize by severity, SLA, customer value, service criticality, and risk.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Correlate alarms across resources.
- And incidents.
- Identify root-cause candidates and prioritize by severity.
- Customer value.
- Service criticality.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for correlation and impact analysis records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate correlation and impact analysis changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for correlation and impact analysis work. |
| API and event behavior | Expose command, query, and event contracts for correlation and impact analysis so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Correlation And Impact Analysis | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate correlation and impact analysis state available through APIs |
| Handle Correlation And Impact Analysis exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Correlation And Impact Analysis performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF642](../../../../references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement), [TMF638](../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639](../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Incident Management

Anchor: `incident-management`

### Capability Intent

Manage incidents from alarms, monitoring, service problems, tickets, field reports, or manual action. Track severity, priority, ownership, bridge, timeline, restoration, and post-incident review.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Manage incidents from alarms.
- Service problems.
- Field reports.
- Or manual action.
- Track severity.
- And post-incident review.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for incident management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate incident management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for incident management work. |
| API and event behavior | Expose command, query, and event contracts for incident management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Incident Management | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate incident management state available through APIs |
| Handle Incident Management exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Incident Management performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF724](../../../../references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Service Problem Management

Anchor: `service-problem-management`

### Capability Intent

Manage service-level problems affecting one or more services/customers. Link alarms, incidents, tickets, inventory, performance, and changes. Track root cause, workaround, fix, and closure.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Manage service-level problems affecting one or more services/customers.
- Track root cause.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for service problem management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate service problem management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for service problem management work. |
| API and event behavior | Expose command, query, and event contracts for service problem management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Service Problem Management | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate service problem management state available through APIs |
| Handle Service Problem Management exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Service Problem Management performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF656](../../../../references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 5: Trouble Ticket Management

Anchor: `trouble-ticket-management`

### Capability Intent

Manage customer, partner, internal, and operational trouble tickets with categorization, priority, SLA, assignment, comments, attachments, resolution, and related products/services/resources.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Manage customer.
- And operational trouble tickets with categorization.
- And related products/services/resources.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for trouble ticket management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate trouble ticket management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for trouble ticket management work. |
| API and event behavior | Expose command, query, and event contracts for trouble ticket management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Trouble Ticket Management | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate trouble ticket management state available through APIs |
| Handle Trouble Ticket Management exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Trouble Ticket Management performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF667](../../../../references/tmforum-open-apis/openapi-specs/TMF667_Document)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 6: Service Test And Diagnostics

Anchor: `service-test-and-diagnostics`

### Capability Intent

Run on-demand, scheduled, pre-activation, post-activation, repair, SLA, line, CPE, connectivity, throughput, reachability, synthetic, and network diagnostics. Link tests to orders, tickets, incidents, changes, and repair closure.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Run on-demand.
- Pre-activation.
- Post-activation.
- Connectivity.
- Reachability.
- And network diagnostics.
- Link tests to orders.
- And repair closure.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for service test and diagnostics records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate service test and diagnostics changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for service test and diagnostics work. |
| API and event behavior | Expose command, query, and event contracts for service test and diagnostics so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Service Test And Diagnostics | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate service test and diagnostics state available through APIs |
| Handle Service Test And Diagnostics exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Service Test And Diagnostics performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF653](../../../../references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement), [TMF638](../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF639](../../../../references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket), [TMF641](../../../../references/tmforum-open-apis/openapi-specs/TMF641_ServiceOrder)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 7: Remediation And Dispatch

Anchor: `remediation-and-dispatch`

### Capability Intent

Recommend fixes, trigger automation, activation rollback, change rollback, field work, vendor escalation, approvals, evidence capture, and closure.

### Primary Personas Supported

- NOC engineer: monitors alarms, impact, incidents, and remediation.
- Service assurance engineer: investigates service degradation and root cause.
- Incident manager: coordinates major incidents, timelines, escalation, and restoration.
- Support escalation user: links customer tickets to network/service problems.
- Field or vendor coordinator: receives dispatch and remediation work.

### Feature Backlog Candidates

- Recommend fixes.
- Trigger automation.
- Activation rollback.
- Change rollback.
- Vendor escalation.
- Evidence capture.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for remediation and dispatch records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate remediation and dispatch changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for remediation and dispatch work. |
| API and event behavior | Expose command, query, and event contracts for remediation and dispatch so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Remediation And Dispatch | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate remediation and dispatch state available through APIs |
| Handle Remediation And Dispatch exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Remediation And Dispatch performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF697](../../../../references/tmforum-open-apis/openapi-specs/TMF697_Work_Order), [TMF701](../../../../references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow), [TMF640](../../../../references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The baseline modules are right, but the NOC feature detail needs stronger operating-room behavior. This app must manage high-volume alarm intake, normalization, deduplication, suppression, correlation, topology/customer impact, incident command, service problem control, trouble ticket linkage, diagnostics, and remediation dispatch with auditable operator and automation actions.

### Enhancements To Add

| Enhancement | Modules | Implementation need |
| --- | --- | --- |
| Raw event intake and normalization control | Alarm Intake And Normalization | Capture source system, event ID, timestamp, payload hash, severity, probable cause, managed object, duplicate key, normalization version, and rejection reason. |
| Alarm triage and suppression workbench | Alarm Intake And Normalization; Correlation And Impact Analysis | Support acknowledge, unacknowledge, group, ungroup, clear, suppress, maintenance suppress, comment, assign, escalate, and bulk triage with audit trail. |
| Correlation and impact engine view | Correlation And Impact Analysis | Show correlation rule version, parent/child alarms, impacted services/resources/sites/customers, confidence, topology freshness, and root-cause hint. |
| Major incident command workflow | Incident Management | Manage severity, commander, bridge, timeline, customer impact, workstreams, executive updates, restoration target, and post-incident review. |
| Service problem and ticket linkage | Service Problem Management; Trouble Ticket Management | Link repeated incidents, known errors, customer tickets, partner tickets, service problems, and remediation tasks without duplicating Customer 360 care cases. |
| Diagnostics and test orchestration | Service Test And Diagnostics | Run service tests, collect results, compare expected service/resource state, attach evidence, and convert failed diagnostics to incident/problem/remediation action. |
| Remediation dispatch handoff | Remediation And Dispatch | Create field work, change request, activation action, workflow task, or vendor remediation with owner, due date, rollback need, and closure evidence. |

### Required Screens

| Screen | Required behavior |
| --- | --- |
| NOC command queue | Severity, age, source, affected domain, correlated group, customer/service impact, owner, SLA/OLA risk, and next action. |
| Alarm detail | Raw source, normalized fields, lifecycle actions, suppression state, correlation, impact, notes, and related incidents/problems/tickets. |
| Impact analysis view | Service/resource/customer/site traversal, confidence, stale inventory warning, affected SLA/enterprise accounts, and communication eligibility. |
| Major incident workspace | Timeline, commander, workstreams, decisions, remediation, communications, evidence, restoration validation, and PIR tasks. |
| Diagnostic result panel | Test request/result, target service/resource, expected/actual result, failure reason, evidence, and next action. |

### Open-Source Decision Points

| Need | Candidate options | Decision prompt |
| --- | --- | --- |
| High-volume event ingestion | PostgreSQL raw ingestion/outbox; Kafka-compatible broker; RabbitMQ | Start with PostgreSQL if volume allows; ask before adding broker or stream processing. |
| Correlation and impact analysis | PostgreSQL rules/queries; Drools/Kogito; graph traversal library | Ask before adding rules or graph technology; require scale or authoring need. |
| Observability integrations | Spring adapters; OpenTelemetry collector; Prometheus/Alertmanager integration | Decide integration targets before adding observability stack dependencies. |
| Wallboard/full-screen command view | Angular/PrimeNG dashboard; separate wallboard route | Add wallboard mode only where NOC operations need it. |

### API/Event/Data Additions

| Area | Additions |
| --- | --- |
| APIs | Raw event ingest, alarm lifecycle actions, correlation run/explain, impact query, incident declare/update/resolve, service problem link, diagnostic run, remediation dispatch. |
| Events | `AlarmIngested`, `AlarmNormalized`, `AlarmCorrelated`, `ImpactCalculated`, `IncidentDeclared`, `IncidentResolved`, `ServiceProblemLinked`, `DiagnosticCompleted`, `RemediationDispatched`. |
| Data | Raw event input remains separate from normalized alarms; NOC owns incidents/problems/tickets while customer care cases remain in Customer And Party 360. |

### First Release Scope

Include raw event intake, alarm triage, correlation/impact baseline, incident workspace, service problem/ticket linkage, diagnostic result capture, and remediation dispatch. Defer advanced ML correlation, broad observability integration, and autonomous remediation until operator workflows are stable.
