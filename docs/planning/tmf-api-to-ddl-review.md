# NOC And Assurance TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `noc_assurance` in suite database `ts_oss_operations_assurance`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF642 | `references/tmforum-open-apis/openapi-specs/TMF642_AlarmManagement/TMF642_Alarm_v5.0.1.oas.yaml` | `ackAlarm`, `alarm`, `clearAlarm`, `commentAlarm`, `groupAlarm`, `unAckAlarm`, `unGroupAlarm` | alarm; alarm_correlation; impact_result; command center references |
| TMF638 | `references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory/TMF638-Service_Inventory_Management-v5.0.0.oas.yaml` | `service` | service_inventory; topology_edge; topology_node; discovered_resource_staging |
| TMF639 | `references/tmforum-open-apis/openapi-specs/TMF639_ResourceInventory/TMF639-Resource_Inventory_Management-v5.0.0.oas.yaml` | `resource` | resource_inventory; identifier_resource; inventory_location_binding; topology; assignment |
| TMF724 | `references/tmforum-open-apis/openapi-specs/TMF724_IncidentManagement/TMF724_Incident_Management_API_v4.0.0_swagger.json` | `diagnoseIncident`, `incident`, `resolveIncident` | operational_incident; operational_command_center_session references |
| TMF656 | `references/tmforum-open-apis/openapi-specs/TMF656_ServiceProblemManagement/TMF656-Service_Problem_Management-v5.0.0.oas.yaml` | `problemAcknowledgement`, `problemGroup`, `problemUnacknowledgement`, `problemUngroup`, `serviceProblem`, `serviceProblemEventRecord` | service_problem; known_error |
| TMF621 | `references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket/TMF621-Trouble_Ticket-v5.0.1.oas.yaml` | `troubleTicket`, `troubleTicketSpecification` | trouble_ticket; service_problem; operational_incident; care_case references in BSS |
| TMF681 | `references/tmforum-open-apis/openapi-specs/TMF681_Communication/TMF681_Communication_Management_API_v4.0.0_swagger.json` | `communicationMessage` | communication_record; notification_template; notification_delivery_attempt references |
| TMF667 | `references/tmforum-open-apis/openapi-specs/TMF667_Document/TMF667_Document_Management_API_v4.0.0_swagger.json` | `document`, `documentSpecification` | customer_document_metadata; control_evidence; audit_evidence_package |
| TMF653 | `references/tmforum-open-apis/openapi-specs/TMF653_ServiceTestManagement/TMF653_Service_Test_Management_API_v4.2.0_swagger.json` | `serviceTest`, `serviceTestSpecification` | service_test_request; service_test_result |
| TMF641 | `references/tmforum-open-apis/openapi-specs/TMF641_ServiceOrder/TMF641_Service_Ordering_Management_API_v4.1.0_swagger.json` | `cancelServiceOrder`, `serviceOrder` | service_order_execution; product_order_decomposition_plan references |
| TMF697 | `references/tmforum-open-apis/openapi-specs/TMF697_Work_Order/TMF697-WorkOrder-v4.0.0.swagger.json` | `cancelWorkOrder`, `workOrder` | work_order; remediation_task; vendor_work_package; build_program |
| TMF701 | `references/tmforum-open-apis/openapi-specs/TMF701_ProcessFlow/TMF701-ProcessFlow-v4.0.0.swagger.json` | `processFlow` | process_definition; process_version; work_queue; task; provisioning_workflow_state |
| TMF640 | `references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration/TMF640_Service_Activation_Management_API_v4.0.0_swagger.json` | `monitor`, `service` | activation_request; activation_response; restriction/reconnection execution references |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_oss_operations_assurance/V001__create_app_schemas_and_starter_tables.sql` under schema `noc_assurance`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `noc_assurance.raw_event_ingestion` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.alarm` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.alarm_correlation` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.impact_result` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.operational_incident` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.service_problem` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.trouble_ticket` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.service_test_request` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.service_test_result` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.remediation_task` | Starter table for NOC And Assurance; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| `noc_assurance.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF642 `ackAlarm` | `noc_assurance.alarm` | `/ackAlarm`, `/ackAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `alarm` | `noc_assurance.alarm` | `/alarm`, `/alarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `clearAlarm` | `noc_assurance.alarm` | `/clearAlarm`, `/clearAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `commentAlarm` | `noc_assurance.alarm` | `/commentAlarm`, `/commentAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `groupAlarm` | `noc_assurance.alarm` | `/groupAlarm`, `/groupAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `unAckAlarm` | `noc_assurance.alarm` | `/unAckAlarm`, `/unAckAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF642 `unGroupAlarm` | `noc_assurance.alarm` | `/unGroupAlarm`, `/unGroupAlarm/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF638 `service` | `noc_assurance.service_problem` | `/service`, `/service/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF639 `resource` | `noc_assurance.raw_event_ingestion` | `/resource`, `/resource/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF724 `diagnoseIncident` | `noc_assurance.operational_incident` | `/diagnoseIncident`, `/diagnoseIncident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF724 `incident` | `noc_assurance.operational_incident` | `/incident`, `/incident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF724 `resolveIncident` | `noc_assurance.operational_incident` | `/resolveIncident`, `/resolveIncident/{id}` | `id`, `href`, `ackTime`, `category`, `clearTime`, `domain`, `incidentDetail`, `incidentResolutionSuggestion` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF656 `problemAcknowledgement` | `noc_assurance.service_problem` | `/problemAcknowledgement`, `/problemAcknowledgement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemGroup` | `noc_assurance.service_problem` | `/problemGroup`, `/problemGroup/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemUnacknowledgement` | `noc_assurance.service_problem` | `/problemUnacknowledgement`, `/problemUnacknowledgement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `problemUngroup` | `noc_assurance.service_problem` | `/problemUngroup`, `/problemUngroup/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `serviceProblem` | `noc_assurance.service_problem` | `/serviceProblem`, `/serviceProblem/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF656 `serviceProblemEventRecord` | `noc_assurance.service_problem` | `/serviceProblemEventRecord`, `/serviceProblemEventRecord/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicket` | `noc_assurance.trouble_ticket` | `/troubleTicket`, `/troubleTicket/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicketSpecification` | `noc_assurance.trouble_ticket` | `/troubleTicketSpecification`, `/troubleTicketSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF681 `communicationMessage` | `noc_assurance.raw_event_ingestion` | `/communicationMessage`, `/communicationMessage/{id}` | `id`, `href`, `content`, `description`, `logFlag`, `messageType`, `priority`, `scheduledSendTime` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF667 `document` | `noc_assurance.raw_event_ingestion` | `/document`, `/document/{id}` | `id`, `href`, `creationDate`, `description`, `documentType`, `lastUpdate`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF667 `documentSpecification` | `noc_assurance.raw_event_ingestion` | `/documentSpecification`, `/documentSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `name`, `version`, `attachment` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF653 `serviceTest` | `noc_assurance.service_test_request` | `/serviceTest`, `/serviceTest/{id}` | `id`, `href`, `description`, `endDateTime`, `mode`, `name`, `startDateTime`, `state` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF653 `serviceTestSpecification` | `noc_assurance.service_test_request` | `/serviceTestSpecification`, `/serviceTestSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `lifecycleStatus`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF641 `cancelServiceOrder` | `noc_assurance.service_problem` | `/cancelServiceOrder`, `/cancelServiceOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF641 `serviceOrder` | `noc_assurance.service_problem` | `/serviceOrder`, `/serviceOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF697 `cancelWorkOrder` | `noc_assurance.remediation_task` | `/cancelWorkOrder`, `/cancelWorkOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF697 `workOrder` | `noc_assurance.remediation_task` | `/workOrder`, `/workOrder/{id}` | `id`, `href`, `cancellationDate`, `cancellationReason`, `category`, `completionDate`, `description`, `expectedCompletionDate` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF701 `processFlow` | `noc_assurance.raw_event_ingestion` | `/processFlow`, `/processFlow/{id}`, `/processFlow/{processFlowId}/taskFlow` | `id`, `href`, `processFlowDate`, `processFlowSpecification`, `channel`, `characteristic`, `relatedEntity`, `relatedParty` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF640 `monitor` | `noc_assurance.raw_event_ingestion` | `/monitor`, `/monitor/{id}` | `id`, `href`, `sourceHref`, `state`, `request`, `response`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF640 `service` | `noc_assurance.service_problem` | `/service`, `/service/{id}` | `id`, `href`, `category`, `description`, `endDate`, `hasStarted`, `isBundle`, `isServiceEnabled` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `noc_assurance.raw_event_ingestion`, `noc_assurance.alarm`, `noc_assurance.alarm_correlation`, `noc_assurance.impact_result`, `noc_assurance.service_test_result`, `noc_assurance.event_outbox` |

## Event Contract Baseline

Events are registered in `noc_assurance.event_contract` using `noc_assurance.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `noc_assurance.raw_event_ingestion` | internal | operational_telemetry | standard |
| `noc_assurance.alarm` | internal | operational_telemetry | standard |
| `noc_assurance.alarm_correlation` | internal | operational_telemetry | standard |
| `noc_assurance.impact_result` | internal | operational_telemetry | standard |
| `noc_assurance.operational_incident` | confidential | business_lifecycle | standard-high |
| `noc_assurance.service_problem` | internal | domain_lifecycle | standard |
| `noc_assurance.trouble_ticket` | confidential | business_lifecycle | standard-high |
| `noc_assurance.service_test_request` | internal | domain_lifecycle | standard |
| `noc_assurance.service_test_result` | internal | operational_telemetry | standard |
| `noc_assurance.remediation_task` | internal | domain_lifecycle | standard |
| `noc_assurance.event_outbox` | internal | operational_telemetry | standard |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_oss_operations_assurance/V002__refine_noc_assurance_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
