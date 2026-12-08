# Master integration design

Integration: `EmployeeLifecycle_Master` (1.0.0). The integration orchestrates employee lifecycle events and optional document-assisted processing.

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
| Global fault | GlobalError assignment, Log_GlobalError, Notification1 and rethrow fault |

## Why OCI Document Understanding is used

The `Ai_ExtractEmployeeDocument` action enables document-assisted employee lifecycle processing. HR requests may arrive with supporting PDF documents containing an employee ID and a lifecycle event. OCI Document Understanding provides text extraction (OCR), allowing the integration to read document content without requiring HR staff to manually transcribe those fields.

The integration maps the supplied Base64 document to the OCI action, iterates through the returned pages and lines, extracts the employee ID and event type, and compares them with the request values where provided. Matching data can proceed to HCM validation and ERP orchestration; missing or mismatched data is intended to be routed for review rather than processed automatically. An AI service fault is handled and logged separately. Requests without a document can follow the standard REST path.

This design aims to reduce manual entry and improve data consistency. Text extraction and field matching do not authenticate a document or authorize an employment change. Live AI execution remains unverified due to an OCI service access restriction.

## Review notes

Exact switch expressions, mapping values, final termination design and exact fault-handler expressions require further evidence. See [fault handling](../../fault-handling/README.md) for the observed handler sequences. The AI path is a prototype; successful live extraction and downstream processing have not been verified. Raw screenshots are withheld pending authorization and removal of environment identifiers. See the [mock HCM](../mock-hcm/README.md) and [mock ERP](../mock-erp/README.md) designs.
