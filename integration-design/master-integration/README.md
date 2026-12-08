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

Exact switch expressions, mapping values, final termination design and exact fault-handler expressions require further evidence. See [fault handling](../../fault-handling/README.md) for the observed handler sequences. The AI path is a prototype; successful live extraction and downstream processing have not been verified. Selected user-provided design screenshots are included below; the visible environment/account header in the first image was redacted. Other original screenshots are not included in this section. See the [mock HCM](../mock-hcm/README.md) and [mock ERP](../mock-erp/README.md) designs.

## Original OIC designer screenshots

These nine screenshots are supplied design views, not execution traces. The OIC title `EmployeeLifecycle_Master_2` appears in some original views; `EmployeeLifecycle_Master` is the portfolio naming convention. AI live execution remains unverified. Images retain their original workflow content; the first image has a redacted environment/account header.

### 1. Trigger and initialization

REST trigger, initial Assign action and beginning of the document-check route.

![Trigger and initialization](screenshots/01_master_trigger_and_initialization.webp)

### 2. AI document processing scope

Request mapper, OCI Document Understanding action, page/line loops and local AI fault handler.

![AI document processing scope](screenshots/02_ai_document_processing_scope.webp)

### 3. Document field extraction

Nested loops and routes for employee ID, event type and skipped lines.

![Document field extraction](screenshots/03_document_field_extraction_loops.webp)

### 4. Document matching and logging

Matched and mismatched document assignments, followed by the extraction logger.

![Document matching and logging](screenshots/04_document_matching_and_logging.webp)

### 5. Document validation scope

Document-status Switch route and the business processing scope.

![Document validation scope](screenshots/05_document_validation_scope.webp)

### 6. HCM invocation and department assignment

Mock HCM request mapper and invoke, plus ERP department assignment.

![HCM invocation and department assignment](screenshots/06_hcm_invoke_and_department_assignment.webp)

### 7. Employee validation and new-hire path

Employee-not-found, missing-email and missing-department routes, plus the new-hire branch.

![Employee validation and new-hire path](screenshots/07_employee_validation_and_new_hire.webp)

### 8. Lifecycle routing

New-hire, transfer and partially visible promotion branches with ERP status switches.

![Lifecycle routing](screenshots/08_lifecycle_event_routing.webp)

### 9. HCM/ERP scope fault handling

Shared default handler assigns error context, logs and rethrows; part of the termination path is visible.

![HCM/ERP scope fault handling](screenshots/09_hcm_erp_scope_fault_handler.webp)
