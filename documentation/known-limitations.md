# Known limitations and verification backlog

| Area | Current limitation | Next verification |
| --- | --- | --- |
| Mock services | Responses are simulated with Assign and Map; no real ERP persistence is demonstrated | Use an authorized sandbox with persistence if needed |
| AI service | Prior reported outer HTTP 500 / OCI 404 NotAuthorizedOrNotFound; exact cause unknown | Verify OCI access/resource settings and run matching/mismatch tests |
| AI input contract | Base64 field exists in the mapper; schema optionality is not established | Confirm no-document and document-only cases separately |
| Resolved IDs | Observed HCM mapper uses incoming request ID | Verify resolved EmployeeId and EventType variables before supporting document-only input |
| Department lookup | Design includes lookup; observed new-hire mapper passes raw department | Verify ERPDepartment usage and fallback rules |
| Termination | Success response observed, outbound INACTIVE constant not confirmed | Inspect mapper expression and actual outbound payload |
| Transfer and invalid employee | No genuine run evidence supplied | Execute isolated test cases |
| Technical faults | Handler action sequences visible; runtime recovery, notification delivery and HTTP fault response unverified | Test controlled mock failures and notification fault isolation |
| Deployed mappings | Provided mapper screenshots show unsaved changes | Validate, save and retest deployed version |
| Security | Actual REST auth and OCI policy configuration withheld or not provided | Configure authorized least-privilege access |
| Reproduction | No integration archive, credentials or environment-specific endpoints | Follow manual reconstruction guide in an authorized environment |

## Evidence and publication

The project has four passed original-version response-level scenarios, two simulated AI scenarios, three scenarios without run evidence and one reported AI access blocker. This is not a production-readiness claim. The repository includes sanitized text descriptions, synthetic examples and mapping/test matrices. Raw employer-environment screenshots and generated run illustrations are excluded. The Excel workbooks are separate local deliverables; CSV equivalents are in the repository.

AI extraction and field matching do not authenticate documents or authorize changes to employment. Production use would require independent approval, identity and authorization controls, auditability, durable state, idempotency and data protection.
