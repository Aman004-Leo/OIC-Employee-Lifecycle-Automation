# Deployment and configuration guide

This is a manual reconstruction guide for an authorized OIC Gen 3 development environment. This repository documents the design; it is not a deployable source archive. The steps below are proposed setup instructions based on the project design, not a verified deployment run.

## Prerequisites

- Authorized OIC Gen 3 design, connection and activation access.
- Permission to use a development tenancy and synthetic employee data.
- REST connection credentials and target base URLs supplied securely by an administrator.
- For the optional AI path: OCI Document Understanding availability and authorized IAM/resource access.
- A REST client or the OIC run interface.

## 1. Build the mock dependencies first

| Order | Component | Configuration |
| --- | --- | --- |
| 1 | Mock HCM | Application-driven REST GET /employee/{employeeId}; use predefined fixtures for EMP1001, EMP1002 and EMP1003 and an explicit not-found fallback |
| 2 | Mock ERP | Application-driven REST POST /erp/employees; initialize variables, route by event type and map a status response |
| 3 | REST invoke connections | Point to activated mock service base URLs; configure an authorized authentication policy and test connections |

Use the [mock HCM design](../integration-design/mock-hcm/README.md), [mock ERP design](../integration-design/mock-erp/README.md) and [API examples](../api-payloads/README.md). The examples are reference contracts, not exported schemas. Verify the required fields in the actual designer. Base URL and relative resource URI must not duplicate the resource path.

## 2. Configure EmployeeLifecycle_Master

1. Create the application-driven integration and configure a REST POST trigger using the designed relative path /employee/lifecycle.
2. Define the request and response JSON structures. Confirm whether documentBase64 can be omitted; the standard REST examples omit it.
3. Initialize lifecycle and document status variables.
4. Reconstruct the master workflow, including the document check, shared HCM/ERP scope, validation routes and lifecycle response mapping.
5. Use the [mapping matrix](../source-to-target-mapping/mapping-summary.csv) as a reference. Confirm resolved employee/event mapping, department lookup usage and termination INACTIVE before deployment.
6. Configure the scope and global fault handlers using the [fault handling design](../fault-handling/README.md). Configure notification recipients only with authorization. Consider protecting notification failure so it does not mask the original fault.
7. Set an appropriate business tracking identifier for test correlation; confirm it is not sensitive. Validate and save all mappings before activation.

## 3. Configure optional OCI document extraction

1. Obtain approved OCI region/compartment configuration and the required service access. Do not use credentials or identifiers from another environment.
2. Configure the native AI_ExtractEmployeeDocument action with the pre-trained model category and the designed text extraction/inline document mode. Confirm the actual wizard options in your tenancy.
3. Map documentBase64 to document data, then iterate through returned pages and lines.
4. Extract employee ID and event type; enforce field presence, uniqueness, supported event values and consistency with the request.
5. Ensure a supplied document that cannot be validated cannot proceed to downstream changes. A missing document follows the separate standard REST path if supported by the schema.
6. If OCI returns NotAuthorizedOrNotFound, ask the authorized administrator to verify access and resource configuration. Do not bypass the validation gate.

The AI path is a prototype; successful live processing has not been established.

## 4. Activate and test

Activate the mock integrations before the master. Obtain the actual master endpoint from the authorized environment. Use the [test matrix](../testing/test-cases.csv) to record actual results separately from expectations.

Example standard request body:

```json
{
  "employeeId": "EMP1001",
  "eventType": "NEW_HIRE"
}
```

For a synthetic PDF, generate a document request locally with Python (standard library):

```python
import base64
import json
from pathlib import Path

document = Path("synthetic-hr-document.pdf").read_bytes()
payload = {
    "employeeId": "EMP1001",
    "eventType": "NEW_HIRE",
    "documentBase64": base64.b64encode(document).decode("ascii"),
}
Path("ai-request.local.json").write_text(json.dumps(payload, indent=2))
```

The PDF should contain the matching employee ID and event type labels. Use synthetic data only; do not commit local document contents or credentials. Send the JSON through the authorized REST client. The document request example is not a live OCI response.

## 5. Operational checks and release readiness

- Verify HTTP and application statuses independently, including the unsupported-event negative case.
- Capture sanitized activity-stream evidence for transfer, invalid employee, termination status and technical fault paths.
- Verify the AI matching and mismatch cases once authorized access is available, including the no-ERP-on-rejection invariant.
- Confirm notification delivery and fault propagation in a controlled development test.
- Before a real deployment, add authorization/approval, persistent state handling, idempotency, duplicate protection, audit controls, secure logging and rollback planning. These are out of scope for the mock portfolio.

Keep the repository private until the owner confirms publication rights and completes a final confidentiality review.
