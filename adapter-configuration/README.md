# Adapter configuration

Master integration: `EmployeeLifecycle_Master` (portfolio naming convention).

| Action | Type | Method / operation | Relative resource URI | Purpose |
| --- | --- | --- | --- | --- |
| EmployeeLifecycleTrigger | REST trigger | POST | `/employee/lifecycle` | Receive lifecycle requests |
| Mock_HCM_REST | REST invoke | GET | `/employee/{employeeId}` | Retrieve mock employee details |
| Mock_ERP_Rest | REST invoke | POST | `/erp/employees` | Submit mapped new-hire data to mock ERP |
| AI_ExtractEmployeeDocument | Native OCI Document Understanding action | Pre-trained model, text extraction | Not a custom REST resource | Extract text from HR documents |

The HCM and new-hire ERP methods and relative URIs, and the AI endpoint name and pre-trained model category, are confirmed by the supplied configuration views. The trigger URI, AI text extraction operation and inline document input are drawn from the earlier project design; the corresponding wizard pages are not included in this evidence.

## Inbound REST trigger

- Role: Trigger; application-driven request/reply.
- Method: POST; relative URI: `/employee/lifecycle`.
- Designed request: JSON containing `employeeId`, `eventType` and optional `documentBase64` for the document-assisted path.
- Response: JSON containing status, employee ID, event type and message. Exact schema optionality and HTTP fault settings require verification.
- Supported lifecycle events: NEW_HIRE, TRANSFER, PROMOTION, TERMINATION.

## Mock HCM REST invoke

- Endpoint name: `Mock_HCM_REST`.
- Description: Retrieve employee details.
- GET `/employee/{employeeId}`; the observed mapper connects the incoming request employee ID directly to the URI template parameter; using the resolved employee ID is a proposed correction for document-only processing.
- No JSON request body is needed. The designed response contains employee identity, email, department, job, manager ID, location and employment status.
- The mock service base URL is environment-specific and should be configured separately from the relative URI.

## Mock ERP REST invoke

- Endpoint name: `Mock_ERP_Rest`; POST `/erp/employees`.
- The new-hire request is mapped from employee details and lifecycle input; the earlier design includes employeeId, employeeName, email, department, job, managerId, location, employmentStatus and eventType.
- The other lifecycle routes are designed to invoke the same mock ERP service with event-specific data; the individual invoke settings have not been verified.
- Termination is designed to map employment status to INACTIVE. The response-status switch selects the appropriate master response.
- The mock ERP service simulates operations; it does not establish persistent changes in a real ERP.

## AI document extraction

- Exact action name shown: `AI_ExtractEmployeeDocument`.
- Service: native OCI Document Understanding; category: Pre-trained models.
- Earlier design: Text Extraction with inline Base64 document content. The selected action and input mode are not visible in the current screenshots.
- Purpose: read supporting HR PDFs, iterate over returned pages and lines, extract employee ID and event type, and compare fields against request values before allowing downstream processing.
- A scope-level fault handler records AI service failures and assigns a document validation status. The intended design rejects unvalidated documents; no successful live AI execution has been established.
- This is text extraction plus deterministic field validation, not document authentication or approval of employment changes.

## Connection and security

Connection base URLs, actual security policies, access types, credentials, OCI region and compartment values are environment-specific. No credentials or tenancy identifiers are published. Configure authorized REST authentication and OCI IAM access in the target environment, then test connectivity. The exact configured policies and access types were not supplied; no particular policy is claimed.

## Configuration evidence

Only technical descriptions are committed. Screenshots with environment identifiers are withheld pending authorization and sanitization. See [payload examples](../api-payloads/README.md) and [mapping rules](../source-to-target-mapping/README.md).
