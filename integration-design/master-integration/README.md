# Master integration design

Integration: `EmployeeLifecycle_Master_2` (1.0.0). The supplied design screenshots show a configured orchestration, not a verified runtime trace.

| Stage | Observed design |
| --- | --- |
| Initialization | Employee lifecycle trigger and Assign action |
| Document processing | `Switch_CheckHRDocument`, Scope1, request mapping and OCI Document Understanding action |
| Text extraction | `ForEachDocumentPages`, `ForEachDocumentLines`, routes `ExtractEmployeeId` and `ExtractEventType`, otherwise `LogSkippedLine` |
| Document comparison | `DocumentMatched` route, matched and mismatched assignments, `LogAIExtractData` |
| AI failure | Default scope handler with unavailable-response assignment, `LogAIServiceFailure` and document status assignment |
| Business processing | `SwitchValidateDocument_Status`, Scope2, `Mock_HCM_REST` map and invoke |
| Employee validation | `Employee_Not_Found`, `Email_Missing`, `Department_Missing` and Otherwise routes |
| ERP processing | `Assign_ERPDepartment`, NEW_HIRE, TRANSFER and PROMOTION routes with mapping, invocation and response-status switches. Termination is partially visible in the supplied design images and supported by original-version test evidence. |
| Technical fault | Shared HCM/ERP scope default handler: error assignment, logger and rethrow fault |

## Review notes

Exact switch expressions, mapping values, final termination design and global fault handler details require further evidence. The AI path is a prototype; successful live extraction and downstream processing have not been verified. Raw screenshots are withheld pending authorization and removal of environment identifiers. Mock service designs will be documented separately after review.
