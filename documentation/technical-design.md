# Technical design — Employee Lifecycle Automation

| Attribute | Detail |
| --- | --- |
| Master integration | EmployeeLifecycle_Master |
| Platform | Oracle Integration Cloud (OIC) Gen 3 |
| Integration pattern | Application-driven REST request/reply |
| Dependencies | Mock HCM, mock ERP, optional OCI Document Understanding |
| Data format | JSON; Base64-encoded PDF for the document-assisted design |
| Scope | Personal portfolio / mock-service demonstration |
| Evidence | Configured design and four original-version response-level tests |

## 1. Purpose and scope

Coordinate employee lifecycle requests between an HR-facing caller, an employee information service and an ERP-facing service. A common interface and routing design reduce the need for separate caller-side integrations. The mock services allow the orchestration to be demonstrated without live HCM or ERP access. The document-assisted prototype aims to reduce manual transcription of employee ID and event type from HR PDFs.

The project does not include production employee records, persistent ERP transactions, document authenticity verification, employment approvals, integration archives or a production deployment.

## 2. Integration components

| Component | Interface | Role |
| --- | --- | --- |
| EmployeeLifecycle_Master | POST /employee/lifecycle (design URI) | Orchestrate requests and return mapped outcomes |
| HCM Employee API | GET /employee/{employeeId} | Return predefined employee details |
| Mock ERP | POST /erp/employees | Simulate lifecycle operation and return status |
| AI_ExtractEmployeeDocument | Native OCI Document Understanding action | Optional pretrained text extraction |

The HCM and new-hire ERP invoke paths are visible in the provided configuration. The master URI and AI operation/input mode come from the earlier design. Individual ERP invoke configurations for other branches are not independently verified. See [adapter configuration](../adapter-configuration/README.md).

## 3. End-to-end orchestration

The [architecture overview](../architecture/README.md) describes the normal and exception paths.

1. Receive the REST request and initialize lifecycle and document processing variables.
2. Check whether supporting document data was provided.
3. If supplied, map the document data to OCI Document Understanding; iterate over pages and lines, extract employee ID and event type and compare the results with the request. Handle service faults locally.
4. Apply the document status gate. Intended behavior is to permit a valid document or the normal no-document path and reject supplied but unvalidated documents.
5. Invoke Mock_HCM_REST to retrieve employee data.
6. Validate employee existence, email and department through the configured Switch routes.
7. Prepare the ERP department assignment and select the lifecycle branch.
8. Map and invoke mock ERP, check the application response status and map the master response.
9. For technical HCM/ERP faults, assign error context, log and rethrow to the global handler; the global handler logs, attempts notification and rethrows.

The configured action sequences are supported by the designer screenshots. Exact switch expressions and several assignment values are not established.

## 4. Lifecycle behavior

| Event | Intended mock operation | Current response-level evidence |
| --- | --- | --- |
| NEW_HIRE | Create employee | Passed |
| TRANSFER | Update organizational details | No run evidence |
| PROMOTION | Update designation | Passed |
| TERMINATION | Deactivate employee | Passed; INACTIVE outbound value unverified |
| Unsupported or empty event | Map failure response | Passed negative test for empty event |

The mock ERP design uses Assign and Map actions. Success responses do not prove persistent employee creation or modification.

## 5. Data mapping

See the [50-row mapping matrix](../source-to-target-mapping/mapping-summary.csv) for source, target, transformation and evidence status.

- HCM request: the observed mapper connects request.employeeId directly to the URI template parameter.
- New hire: eight employee fields from the HCM response map directly to ERP; the event type source is cropped.
- Promotion response: ERP status and employee ID and the EventType variable map to the master response; message source is cropped.
- Document request: request.documentBase64 maps to OCI document data.
- Department lookup: design reference uses EmployeeOnboarding_Department to normalize department codes. The observed new-hire mapper still uses the direct HCM department.
- Proposed correction for document-only requests: map resolved EmployeeId and EventType variables consistently, and confirm the schema permits omitted request values.
- Termination: confirm that the outbound status is the intended INACTIVE constant.

Mapper screenshots display unsaved changes. Treat them as design evidence, not proof of active deployed mappings.

## 6. Intelligent document processing

OCI Document Understanding was selected to extract text from supporting HR documents without manual re-entry. The configured action uses the pre-trained model category. The earlier design uses inline Base64 input and text extraction; the selected operation and input mode are not independently visible in the provided wizard view.

The integration uses deterministic parsing of the returned page/line text and compares employee ID and event type. Exact extraction counts, duplicate/missing-field conditions and gate expressions need verification. Text extraction cannot establish whether a document is authentic or whether a lifecycle change is authorized. Human or authoritative system approval is required for any production use.

An earlier reported OCI NotAuthorizedOrNotFound response prevented successful live validation. See [known limitations](known-limitations.md).

## 7. Error management and observability

Business failures are handled by response mappings. Technical errors use the AI default handler, shared HCM/ERP default handler, and global fault handler. The latter contains GlobalError, Log_GlobalError, Notification1 and Re-throw fault. Notification delivery and exact fault fields are unverified. See [fault handling](../fault-handling/README.md).

For operational use, track employee ID and event type when appropriate, avoid logging sensitive payloads or Base64 documents, retain a sanitized correlation reference and distinguish application status from HTTP status. These are recommendations, not claims of configured production monitoring.

## 8. Security and deployment

Use authorized service identities, least-privilege OCI access and environment-specific REST connections. Authentication policies and OCI resource identifiers are not included. See the [deployment and configuration guide](deployment-guide.md) for a manual reconstruction and validation approach. No importable integration archive is provided.

## 9. Test status

Four original-version response-level cases have user-provided run evidence. Two AI illustrations are simulated, three cases lack run evidence and one is blocked by a reported AI access issue. Refer to [testing](../testing/README.md) for the exact outcomes and reproduction steps. No live integration execution or production release is claimed by this document.
