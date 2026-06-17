# NOC And Assurance P03 - Incident, Service Problem, And Trouble Ticket Management Development Tasks

Suite: 04 OSS Operations And Assurance

App: NOC And Assurance

App slug: `noc-and-assurance`

Implementation repository: `ts-oss-ops-noc-and-assurance`

Phase: P03 - Incident, Service Problem, And Trouble Ticket Management

Phase file: `P03-incident-service-problem-and-trouble-ticket-management.md`

Phase rationale: Build the Incident Management, Service Problem Management, Trouble Ticket Management capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: NOC And Assurance can execute the Incident Management, Service Problem Management, Trouble Ticket Management workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Incident Management](../features/incident-management.md)
- [Service Problem Management](../features/service-problem-management.md)
- [Trouble Ticket Management](../features/trouble-ticket-management.md)

## Phase Tasks

### DT-04-noc-and-assurance-P03-T001: Build Incident Management API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P0 |
| Source evidence | [Incident Management](../features/incident-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Incident Management |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/IncidentManagementController.java`, `noc_and_assurance.incident_management`, `contracts/events/IncidentManagementStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management` |
| Dependencies | DT-04-noc-and-assurance-P01-T013 |
| Outputs | `IncidentManagementController`, `IncidentManagementService`, `noc_and_assurance.incident_management` migration, `IncidentManagementStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management` using TMF621, TMF642, TMF656, TMF667, TMF681, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Incident Management` state in `noc_and_assurance.incident_management` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `IncidentManagementStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas NOC analyst, Incident commander, Service assurance engineer and objects Assurance object or control, Operational incident, Incident severity and priority, Escalation path; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.incident_management.id`, and appends `IncidentManagementStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Incident Management` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.incident_management` is required.

#### Definition Of Done

- `IncidentManagementController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.incident_management` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management`, `noc_and_assurance.incident_management`, and `IncidentManagementStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management` return `403` and write a denial audit row instead of exposing `Incident Management` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.incident_management` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `IncidentManagementStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Incident Management` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.incident_management` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `IncidentManagementService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/incident-management` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.incident_management` columns and indexes; event replay tests validate `contracts/events/IncidentManagementStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P03-T002: Build Incident Management workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P1 |
| Source evidence | [Incident Management](../features/incident-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Incident Management |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/incident-management/`, `tests/e2e/incident-management.spec.ts`, Grafana panel `incident-management`, and `docs/operations-runbook.md#incident-management` |
| Dependencies | DT-04-noc-and-assurance-P03-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/incident-management/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas NOC analyst, Incident commander, Service assurance engineer.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/incident-management`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Incident Management` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `incident-management` refreshes, then it shows the metric and links to `docs/operations-runbook.md#incident-management`.

#### Definition Of Done

- `frontend/src/app/pages/incident-management/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/incident-management.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Incident Management` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Incident Management` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/incident-management.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P03-T003: Build Service Problem Management API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P0 |
| Source evidence | [Service Problem Management](../features/service-problem-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Problem Management |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/ServiceProblemManagementController.java`, `noc_and_assurance.service_problem_management`, `contracts/events/ServiceProblemManagementStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management` |
| Dependencies | DT-04-noc-and-assurance-P03-T001 |
| Outputs | `ServiceProblemManagementController`, `ServiceProblemManagementService`, `noc_and_assurance.service_problem_management` migration, `ServiceProblemManagementStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management` using TMF621, TMF642, TMF653, TMF656, TMF681, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Service Problem Management` state in `noc_and_assurance.service_problem_management` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ServiceProblemManagementStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas Service assurance engineer, Network domain SME, Service desk or care agent and objects Assurance object or control, Service problem record, Known error link, Workaround decision; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.service_problem_management.id`, and appends `ServiceProblemManagementStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Service Problem Management` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.service_problem_management` is required.

#### Definition Of Done

- `ServiceProblemManagementController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.service_problem_management` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management`, `noc_and_assurance.service_problem_management`, and `ServiceProblemManagementStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management` return `403` and write a denial audit row instead of exposing `Service Problem Management` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.service_problem_management` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ServiceProblemManagementStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Service Problem Management` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.service_problem_management` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ServiceProblemManagementService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/service-problem-management` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.service_problem_management` columns and indexes; event replay tests validate `contracts/events/ServiceProblemManagementStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P03-T004: Build Service Problem Management workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P1 |
| Source evidence | [Service Problem Management](../features/service-problem-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Problem Management |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/service-problem-management/`, `tests/e2e/service-problem-management.spec.ts`, Grafana panel `service-problem-management`, and `docs/operations-runbook.md#service-problem-management` |
| Dependencies | DT-04-noc-and-assurance-P03-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/service-problem-management/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas Service assurance engineer, Network domain SME, Service desk or care agent.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/service-problem-management`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Service Problem Management` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `service-problem-management` refreshes, then it shows the metric and links to `docs/operations-runbook.md#service-problem-management`.

#### Definition Of Done

- `frontend/src/app/pages/service-problem-management/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/service-problem-management.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Service Problem Management` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Service Problem Management` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/service-problem-management.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P03-T005: Build Trouble Ticket Management API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P0 |
| Source evidence | [Trouble Ticket Management](../features/trouble-ticket-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Trouble Ticket Management |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/TroubleTicketManagementController.java`, `noc_and_assurance.trouble_ticket_management`, `contracts/events/TroubleTicketManagementStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management` |
| Dependencies | DT-04-noc-and-assurance-P03-T003 |
| Outputs | `TroubleTicketManagementController`, `TroubleTicketManagementService`, `noc_and_assurance.trouble_ticket_management` migration, `TroubleTicketManagementStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management` using TMF621, TMF653, TMF656, TMF667, TMF681, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Trouble Ticket Management` state in `noc_and_assurance.trouble_ticket_management` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `TroubleTicketManagementStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas Service desk or care agent, NOC analyst, Enterprise service manager and objects Assurance object or control, Trouble ticket, Operational ticket state, Customer communication note; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.trouble_ticket_management.id`, and appends `TroubleTicketManagementStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Trouble Ticket Management` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.trouble_ticket_management` is required.

#### Definition Of Done

- `TroubleTicketManagementController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.trouble_ticket_management` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management`, `noc_and_assurance.trouble_ticket_management`, and `TroubleTicketManagementStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management` return `403` and write a denial audit row instead of exposing `Trouble Ticket Management` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.trouble_ticket_management` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `TroubleTicketManagementStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Trouble Ticket Management` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.trouble_ticket_management` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `TroubleTicketManagementService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/trouble-ticket-management` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.trouble_ticket_management` columns and indexes; event replay tests validate `contracts/events/TroubleTicketManagementStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P03-T006: Build Trouble Ticket Management workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P1 |
| Source evidence | [Trouble Ticket Management](../features/trouble-ticket-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Trouble Ticket Management |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/trouble-ticket-management/`, `tests/e2e/trouble-ticket-management.spec.ts`, Grafana panel `trouble-ticket-management`, and `docs/operations-runbook.md#trouble-ticket-management` |
| Dependencies | DT-04-noc-and-assurance-P03-T005 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/trouble-ticket-management/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas Service desk or care agent, NOC analyst, Enterprise service manager.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/trouble-ticket-management`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Trouble Ticket Management` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `trouble-ticket-management` refreshes, then it shows the metric and links to `docs/operations-runbook.md#trouble-ticket-management`.

#### Definition Of Done

- `frontend/src/app/pages/trouble-ticket-management/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/trouble-ticket-management.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Trouble Ticket Management` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Trouble Ticket Management` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/trouble-ticket-management.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P03-T007: Prove Incident, Service Problem, And Trouble Ticket Management release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P03 - Incident, Service Problem, And Trouble Ticket Management |
| Priority | P1 |
| Source evidence | [Incident Management](../features/incident-management.md), [Service Problem Management](../features/service-problem-management.md), [Trouble Ticket Management](../features/trouble-ticket-management.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Incident, Service Problem, And Trouble Ticket Management |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/incident-service-problem-and-trouble-ticket-management.spec.ts`, `docs/release-notes/incident-service-problem-and-trouble-ticket-management.md`, Grafana dashboard `incident-service-problem-and-trouble-ticket-management`, and replay fixtures |
| Dependencies | DT-04-noc-and-assurance-P03-T002, DT-04-noc-and-assurance-P03-T004, DT-04-noc-and-assurance-P03-T006 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `incident-service-problem-and-trouble-ticket-management` covering Incident Management, Service Problem Management, Trouble Ticket Management, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `noc_and_assurance.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/incident-service-problem-and-trouble-ticket-management.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P03-incident-service-problem-and-trouble-ticket-management.md` are complete, when `tests/release/incident-service-problem-and-trouble-ticket-management.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `incident-service-problem-and-trouble-ticket-management`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/incident-service-problem-and-trouble-ticket-management.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/incident-service-problem-and-trouble-ticket-management.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `incident-service-problem-and-trouble-ticket-management` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/incident-service-problem-and-trouble-ticket-management.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
