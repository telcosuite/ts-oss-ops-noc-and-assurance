# NOC And Assurance P05 - Diagnostics, Remediation, Restoration, And Release Readiness Development Tasks

Suite: 04 OSS Operations And Assurance

App: NOC And Assurance

App slug: `noc-and-assurance`

Implementation repository: `ts-oss-ops-noc-and-assurance`

Phase: P05 - Diagnostics, Remediation, Restoration, And Release Readiness

Phase file: `P05-diagnostics-remediation-restoration-and-release-readiness.md`

Phase rationale: Build the Service Test And Diagnostics, Remediation And Dispatch, Restoration Validation Suppression And RCA capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: NOC And Assurance can execute the Service Test And Diagnostics, Remediation And Dispatch, Restoration Validation Suppression And RCA workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Service Test And Diagnostics](../features/service-test-and-diagnostics.md)
- [Remediation And Dispatch](../features/remediation-and-dispatch.md)
- [Restoration Validation Suppression And RCA](../features/restoration-validation-suppression-and-rca.md)

## Phase Tasks

### DT-04-noc-and-assurance-P05-T001: Build Service Test And Diagnostics API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P0 |
| Source evidence | [Service Test And Diagnostics](../features/service-test-and-diagnostics.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Test And Diagnostics |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/ServiceTestAndDiagnosticsController.java`, `noc_and_assurance.service_test_and_diagnostics`, `contracts/events/ServiceTestAndDiagnosticsStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics` |
| Dependencies | DT-04-noc-and-assurance-P01-T013 |
| Outputs | `ServiceTestAndDiagnosticsController`, `ServiceTestAndDiagnosticsService`, `noc_and_assurance.service_test_and_diagnostics` migration, `ServiceTestAndDiagnosticsStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics` using TMF621, TMF638, TMF639, TMF640, TMF641, TMF653, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Service Test And Diagnostics` state in `noc_and_assurance.service_test_and_diagnostics` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ServiceTestAndDiagnosticsStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas NOC analyst, Service assurance engineer, Service desk or care agent and objects Assurance object or control, Diagnostic request, Diagnostic result, Test catalog entry; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.service_test_and_diagnostics.id`, and appends `ServiceTestAndDiagnosticsStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Service Test And Diagnostics` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.service_test_and_diagnostics` is required.

#### Definition Of Done

- `ServiceTestAndDiagnosticsController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.service_test_and_diagnostics` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics`, `noc_and_assurance.service_test_and_diagnostics`, and `ServiceTestAndDiagnosticsStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics` return `403` and write a denial audit row instead of exposing `Service Test And Diagnostics` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.service_test_and_diagnostics` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ServiceTestAndDiagnosticsStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Service Test And Diagnostics` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.service_test_and_diagnostics` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ServiceTestAndDiagnosticsService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/service-test-and-diagnostics` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.service_test_and_diagnostics` columns and indexes; event replay tests validate `contracts/events/ServiceTestAndDiagnosticsStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P05-T002: Build Service Test And Diagnostics workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P1 |
| Source evidence | [Service Test And Diagnostics](../features/service-test-and-diagnostics.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Test And Diagnostics |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/service-test-and-diagnostics/`, `tests/e2e/service-test-and-diagnostics.spec.ts`, Grafana panel `service-test-and-diagnostics`, and `docs/operations-runbook.md#service-test-and-diagnostics` |
| Dependencies | DT-04-noc-and-assurance-P05-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/service-test-and-diagnostics/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas NOC analyst, Service assurance engineer, Service desk or care agent.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/service-test-and-diagnostics`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Service Test And Diagnostics` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `service-test-and-diagnostics` refreshes, then it shows the metric and links to `docs/operations-runbook.md#service-test-and-diagnostics`.

#### Definition Of Done

- `frontend/src/app/pages/service-test-and-diagnostics/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/service-test-and-diagnostics.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Service Test And Diagnostics` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Service Test And Diagnostics` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/service-test-and-diagnostics.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P05-T003: Build Remediation And Dispatch API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P0 |
| Source evidence | [Remediation And Dispatch](../features/remediation-and-dispatch.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Remediation And Dispatch |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/RemediationAndDispatchController.java`, `noc_and_assurance.remediation_and_dispatch`, `contracts/events/RemediationAndDispatchStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch` |
| Dependencies | DT-04-noc-and-assurance-P05-T001 |
| Outputs | `RemediationAndDispatchController`, `RemediationAndDispatchService`, `noc_and_assurance.remediation_and_dispatch` migration, `RemediationAndDispatchStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch` using TMF621, TMF640, TMF697, TMF701, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Remediation And Dispatch` state in `noc_and_assurance.remediation_and_dispatch` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `RemediationAndDispatchStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas NOC analyst, SRE or automation engineer, Field dispatcher and objects Assurance object or control, Remediation task, Automation or rollback decision, Field dispatch request; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.remediation_and_dispatch.id`, and appends `RemediationAndDispatchStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Remediation And Dispatch` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.remediation_and_dispatch` is required.

#### Definition Of Done

- `RemediationAndDispatchController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.remediation_and_dispatch` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch`, `noc_and_assurance.remediation_and_dispatch`, and `RemediationAndDispatchStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch` return `403` and write a denial audit row instead of exposing `Remediation And Dispatch` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.remediation_and_dispatch` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `RemediationAndDispatchStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Remediation And Dispatch` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.remediation_and_dispatch` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `RemediationAndDispatchService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/remediation-and-dispatch` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.remediation_and_dispatch` columns and indexes; event replay tests validate `contracts/events/RemediationAndDispatchStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P05-T004: Build Remediation And Dispatch workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P1 |
| Source evidence | [Remediation And Dispatch](../features/remediation-and-dispatch.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Remediation And Dispatch |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/remediation-and-dispatch/`, `tests/e2e/remediation-and-dispatch.spec.ts`, Grafana panel `remediation-and-dispatch`, and `docs/operations-runbook.md#remediation-and-dispatch` |
| Dependencies | DT-04-noc-and-assurance-P05-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/remediation-and-dispatch/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas NOC analyst, SRE or automation engineer, Field dispatcher.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/remediation-and-dispatch`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Remediation And Dispatch` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `remediation-and-dispatch` refreshes, then it shows the metric and links to `docs/operations-runbook.md#remediation-and-dispatch`.

#### Definition Of Done

- `frontend/src/app/pages/remediation-and-dispatch/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/remediation-and-dispatch.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Remediation And Dispatch` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Remediation And Dispatch` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/remediation-and-dispatch.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P05-T005: Build Restoration Validation Suppression And RCA API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P0 |
| Source evidence | [Restoration Validation Suppression And RCA](../features/restoration-validation-suppression-and-rca.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Restoration Validation Suppression And RCA |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/ossoperationsassurance/nocandassurance/RestorationValidationSuppressionAndRcaController.java`, `noc_and_assurance.restoration_validation_suppression_and_rca`, `contracts/events/RestorationValidationSuppressionAndRcaStateChangedEvent.json`, and `/api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca` |
| Dependencies | DT-04-noc-and-assurance-P05-T003 |
| Outputs | `RestorationValidationSuppressionAndRcaController`, `RestorationValidationSuppressionAndRcaService`, `noc_and_assurance.restoration_validation_suppression_and_rca` migration, `RestorationValidationSuppressionAndRcaStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca` using TMF642, TMF653, TMF656, TMF667, TMF681, TMF724, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Restoration Validation Suppression And RCA` state in `noc_and_assurance.restoration_validation_suppression_and_rca` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `RestorationValidationSuppressionAndRcaStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas Incident commander, Maintenance coordinator, Service assurance engineer and objects Assurance object or control, Restoration validation package, Suppression rule or instance, RCA record; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `noc_and_assurance.restoration_validation_suppression_and_rca.id`, and appends `RestorationValidationSuppressionAndRcaStateChangedEvent` to `noc_and_assurance.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Restoration Validation Suppression And RCA` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `noc_and_assurance.restoration_validation_suppression_and_rca` is required.

#### Definition Of Done

- `RestorationValidationSuppressionAndRcaController`, service, repository, DTOs, validation, error model, and migration for `noc_and_assurance.restoration_validation_suppression_and_rca` are committed under `ts-oss-ops-noc-and-assurance`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca`, `noc_and_assurance.restoration_validation_suppression_and_rca`, and `RestorationValidationSuppressionAndRcaStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca` return `403` and write a denial audit row instead of exposing `Restoration Validation Suppression And RCA` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `noc_and_assurance.restoration_validation_suppression_and_rca` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `RestorationValidationSuppressionAndRcaStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Restoration Validation Suppression And RCA` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `noc_and_assurance.restoration_validation_suppression_and_rca` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `RestorationValidationSuppressionAndRcaService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/04-oss-operations-assurance/noc-and-assurance/v1/restoration-validation-suppression-and-rca` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `noc_and_assurance.restoration_validation_suppression_and_rca` columns and indexes; event replay tests validate `contracts/events/RestorationValidationSuppressionAndRcaStateChangedEvent.json` and `noc_and_assurance.event_outbox` ordering.

### DT-04-noc-and-assurance-P05-T006: Build Restoration Validation Suppression And RCA workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P1 |
| Source evidence | [Restoration Validation Suppression And RCA](../features/restoration-validation-suppression-and-rca.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Restoration Validation Suppression And RCA |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/restoration-validation-suppression-and-rca/`, `tests/e2e/restoration-validation-suppression-and-rca.spec.ts`, Grafana panel `restoration-validation-suppression-and-rca`, and `docs/operations-runbook.md#restoration-validation-suppression-and-rca` |
| Dependencies | DT-04-noc-and-assurance-P05-T005 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/restoration-validation-suppression-and-rca/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas Incident commander, Maintenance coordinator, Service assurance engineer.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/noc-and-assurance/restoration-validation-suppression-and-rca`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Restoration Validation Suppression And RCA` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `restoration-validation-suppression-and-rca` refreshes, then it shows the metric and links to `docs/operations-runbook.md#restoration-validation-suppression-and-rca`.

#### Definition Of Done

- `frontend/src/app/pages/restoration-validation-suppression-and-rca/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/restoration-validation-suppression-and-rca.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Restoration Validation Suppression And RCA` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Restoration Validation Suppression And RCA` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/restoration-validation-suppression-and-rca.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-04-noc-and-assurance-P05-T007: Prove Diagnostics, Remediation, Restoration, And Release Readiness release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| Priority | P1 |
| Source evidence | [Service Test And Diagnostics](../features/service-test-and-diagnostics.md), [Remediation And Dispatch](../features/remediation-and-dispatch.md), [Restoration Validation Suppression And RCA](../features/restoration-validation-suppression-and-rca.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../noc-and-assurance.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Diagnostics, Remediation, Restoration, And Release Readiness |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/diagnostics-remediation-restoration-and-release-readiness.spec.ts`, `docs/release-notes/diagnostics-remediation-restoration-and-release-readiness.md`, Grafana dashboard `diagnostics-remediation-restoration-and-release-readiness`, and replay fixtures |
| Dependencies | DT-04-noc-and-assurance-P05-T002, DT-04-noc-and-assurance-P05-T004, DT-04-noc-and-assurance-P05-T006 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `diagnostics-remediation-restoration-and-release-readiness` covering Service Test And Diagnostics, Remediation And Dispatch, Restoration Validation Suppression And RCA, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `noc_and_assurance.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/diagnostics-remediation-restoration-and-release-readiness.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P05-diagnostics-remediation-restoration-and-release-readiness.md` are complete, when `tests/release/diagnostics-remediation-restoration-and-release-readiness.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `diagnostics-remediation-restoration-and-release-readiness`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/diagnostics-remediation-restoration-and-release-readiness.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/diagnostics-remediation-restoration-and-release-readiness.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `diagnostics-remediation-restoration-and-release-readiness` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/diagnostics-remediation-restoration-and-release-readiness.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
