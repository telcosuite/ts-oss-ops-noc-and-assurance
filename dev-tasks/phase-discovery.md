# NOC And Assurance Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | 04 OSS Operations And Assurance |
| App | NOC And Assurance |
| App slug | `noc-and-assurance` |
| Implementation repo | `ts-oss-ops-noc-and-assurance` |
| Database | `ts_oss_operations_assurance` |
| Schema | `noc_and_assurance` |
| APIs | see app TMF review (`planning/suite-details/tmf-api-ddl-reviews/{app-slug}.md`) |
| Generated date | 2026-06-17 |
| Phase/task signature | 5 phases / P01=14, P02=5, P03=7, P04=5, P05=7 |

Phase count decision: 5 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 10 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: Alarm Intake And Normalization | [../features/alarm-intake-and-normalization.md](../features/alarm-intake-and-normalization.md) | Present |
| Feature: Correlation And Impact Analysis | [../features/correlation-and-impact-analysis.md](../features/correlation-and-impact-analysis.md) | Present |
| Feature: Incident Management | [../features/incident-management.md](../features/incident-management.md) | Present |
| Feature: Major Incident And War Room | [../features/major-incident-and-war-room.md](../features/major-incident-and-war-room.md) | Present |
| Feature: Outage Impact And Proactive Communication | [../features/outage-impact-and-proactive-communication.md](../features/outage-impact-and-proactive-communication.md) | Present |
| Feature: Remediation And Dispatch | [../features/remediation-and-dispatch.md](../features/remediation-and-dispatch.md) | Present |
| Feature: Restoration Validation Suppression And RCA | [../features/restoration-validation-suppression-and-rca.md](../features/restoration-validation-suppression-and-rca.md) | Present |
| Feature: Service Problem Management | [../features/service-problem-management.md](../features/service-problem-management.md) | Present |
| Feature: Service Test And Diagnostics | [../features/service-test-and-diagnostics.md](../features/service-test-and-diagnostics.md) | Present |
| Feature: Trouble Ticket Management | [../features/trouble-ticket-management.md](../features/trouble-ticket-management.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-oss-ops-noc-and-assurance`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [Alarm Intake And Normalization](../features/alarm-intake-and-normalization.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P02-T001, DT-04-noc-and-assurance-P02-T002, DT-04-noc-and-assurance-P02-T005 | P02 - Alarm Intake, Normalization, And Correlation |
| [Correlation And Impact Analysis](../features/correlation-and-impact-analysis.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P02-T003, DT-04-noc-and-assurance-P02-T004, DT-04-noc-and-assurance-P02-T005 | P02 - Alarm Intake, Normalization, And Correlation |
| [Incident Management](../features/incident-management.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P03-T001, DT-04-noc-and-assurance-P03-T002, DT-04-noc-and-assurance-P03-T007 | P03 - Incident, Service Problem, And Trouble Ticket Management |
| [Major Incident And War Room](../features/major-incident-and-war-room.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P04-T001, DT-04-noc-and-assurance-P04-T002, DT-04-noc-and-assurance-P04-T005 | P04 - Major Incident, War Room, And Outage Impact |
| [Outage Impact And Proactive Communication](../features/outage-impact-and-proactive-communication.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P04-T003, DT-04-noc-and-assurance-P04-T004, DT-04-noc-and-assurance-P04-T005 | P04 - Major Incident, War Room, And Outage Impact |
| [Remediation And Dispatch](../features/remediation-and-dispatch.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P05-T003, DT-04-noc-and-assurance-P05-T004, DT-04-noc-and-assurance-P05-T007 | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| [Restoration Validation Suppression And RCA](../features/restoration-validation-suppression-and-rca.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P05-T005, DT-04-noc-and-assurance-P05-T006, DT-04-noc-and-assurance-P05-T007 | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| [Service Problem Management](../features/service-problem-management.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P03-T003, DT-04-noc-and-assurance-P03-T004, DT-04-noc-and-assurance-P03-T007 | P03 - Incident, Service Problem, And Trouble Ticket Management |
| [Service Test And Diagnostics](../features/service-test-and-diagnostics.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P05-T001, DT-04-noc-and-assurance-P05-T002, DT-04-noc-and-assurance-P05-T007 | P05 - Diagnostics, Remediation, Restoration, And Release Readiness |
| [Trouble Ticket Management](../features/trouble-ticket-management.md) | F-noc-and-assurance-001 |  | DT-04-noc-and-assurance-P03-T005, DT-04-noc-and-assurance-P03-T006, DT-04-noc-and-assurance-P03-T007 | P03 - Incident, Service Problem, And Trouble Ticket Management |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-oss-ops-noc-and-assurance`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-oss-ops-noc-and-assurance` can run Angular and Spring Boot, apply `noc_and_assurance` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-alarm-intake-normalization-and-correlation.md](P02-alarm-intake-normalization-and-correlation.md) | 5 | Build the Alarm Intake And Normalization, Correlation And Impact Analysis capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | NOC And Assurance can execute the Alarm Intake And Normalization, Correlation And Impact Analysis workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests. |
| [P03-incident-service-problem-and-trouble-ticket-management.md](P03-incident-service-problem-and-trouble-ticket-management.md) | 7 | Build the Incident Management, Service Problem Management, Trouble Ticket Management capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | NOC And Assurance can execute the Incident Management, Service Problem Management, Trouble Ticket Management workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests. |
| [P04-major-incident-war-room-and-outage-impact.md](P04-major-incident-war-room-and-outage-impact.md) | 5 | Build the Major Incident And War Room, Outage Impact And Proactive Communication capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | NOC And Assurance can execute the Major Incident And War Room, Outage Impact And Proactive Communication workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests. |
| [P05-diagnostics-remediation-restoration-and-release-readiness.md](P05-diagnostics-remediation-restoration-and-release-readiness.md) | 7 | Build the Service Test And Diagnostics, Remediation And Dispatch, Restoration Validation Suppression And RCA capability cluster for NOC And Assurance, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | NOC And Assurance can execute the Service Test And Diagnostics, Remediation And Dispatch, Restoration Validation Suppression And RCA workflows through UI, API, `noc_and_assurance` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-oss-ops-noc-and-assurance`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/04-oss-operations-assurance/noc-and-assurance --strict` after refresh.
- Re-run the mirror driver after validation so `ts-oss-ops-noc-and-assurance/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
