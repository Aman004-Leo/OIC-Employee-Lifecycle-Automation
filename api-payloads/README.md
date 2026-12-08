# API payload examples

Master integration: `EmployeeLifecycle_Master`.

| Operation | Relative path | Example |
| --- | --- | --- |
| Master request | POST /employee/lifecycle | [Request](master-request.json) |
| Master success | Response | [Success](master-success-response.json) |
| Master business failure | Response | [Failure](master-failure-response.json) |
| Mock HCM | GET /employee/{employeeId} | [Response example](mock-hcm-response.example.json) |
| Mock ERP | POST /erp/employees | [Request example](mock-erp-request.example.json), [response example](mock-erp-response.example.json) |
| Document-assisted request | POST /employee/lifecycle | [AI request example](ai-document-request.example.json) |

The master request and response examples reproduce the fields and messages of earlier user-provided original-version test screenshots. HTTP 200 was observed for both the new-hire success and unsupported-event business failure. The master trigger URI is from the earlier design. The mock examples use synthetic employee data and the earlier designed contracts; the mock ERP response values are illustrative, not a verified wire response. No internal URLs or authentication secrets are included.

For TRANSFER, PROMOTION and TERMINATION, change eventType in the master request. The intended termination ERP request sets employmentStatus to INACTIVE; confirm the deployed mapper. A separate document-assisted example contains a Base64 placeholder, which must be replaced by actual encoded synthetic PDF bytes to execute. The optionality of documentBase64 in the deployed schema requires verification. OCI text extraction output is processed into employee ID and event type; successful live extraction remains unverified. The examples do not include a fabricated OCI response or claim to be actual execution records.
