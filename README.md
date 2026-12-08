# OIC Employee Lifecycle Automation

A portfolio project demonstrating REST-based employee lifecycle orchestration using Oracle Integration Cloud (OIC) Gen 3 and mock HCM and ERP services.

## Overview

`EmployeeLifecycle_Master` routes employee lifecycle events (new hire, transfer, promotion and termination), retrieves employee information from a mock HCM service, validates the data and maps it to a mock ERP service. An optional intelligent document processing prototype uses OCI Document Understanding to extract employee identifiers and lifecycle events.

## Why OCI Document Understanding is used

The `Ai_ExtractEmployeeDocument` action enables document-assisted employee lifecycle processing. HR requests may arrive with supporting PDF documents containing an employee ID and a lifecycle event. OCI Document Understanding provides text extraction (OCR), allowing the integration to read document content without requiring HR staff to manually transcribe those fields.

The integration maps the supplied Base64 document to the OCI action, iterates through the returned pages and lines, extracts the employee ID and event type, and compares them with the request values where provided. Matching data can proceed to HCM validation and ERP orchestration; missing or mismatched data is intended to be routed for review rather than processed automatically. An AI service fault is handled and logged separately. Requests without a document can follow the standard REST path.

This design aims to reduce manual entry and improve data consistency. Text extraction and field matching do not authenticate a document or authorize an employment change. Live AI execution remains unverified due to an OCI service access restriction.

## Technology

- Oracle Integration Cloud Gen 3
- REST adapters and JSON payloads
- Data mapping, Switch, Assign, For Each and Scope actions
- OCI Document Understanding (prototype)
- Scope-level and global fault handling, logging and notification

## Architecture

```mermaid
flowchart TD
  A[REST request] --> B[Initialize variables]
  B --> C{Document provided?}
  C -->|Yes| D[OCI Document Understanding prototype]
  D --> E[Extract and compare fields]
  D -->|Service fault| F[Handle and log AI failure]
  C -->|No| G[Document status validation]
  E --> G
  F --> G
  G -->|Accepted| H[Mock HCM]
  G -->|Rejected| R[Failure response]
  H --> I[Employee validation]
  I -->|Accepted| J[Lifecycle routing and mapping]
  I -->|Rejected| R
  J --> K[Mock ERP]
  K --> L[Response mapping]
```

This diagram is a conceptual representation of the configured design, not a runtime trace.

## Documentation

- [Master integration design](integration-design/master-integration/README.md)
- [Mock HCM integration design](integration-design/mock-hcm/README.md)
- [Mock ERP integration design](integration-design/mock-erp/README.md)
- [Adapter configuration](adapter-configuration/README.md)
- [Source-to-target mapping](source-to-target-mapping/README.md)
- [Fault handling and exception management](fault-handling/README.md)
- [API payload examples](api-payloads/README.md)
- [Testing and verification](testing/README.md)

## Implementation status and limitations

The original master integration has user-provided execution evidence for new hire, promotion, termination and unsupported event handling (four passed response-level scenarios). The test matrix tracks ten scenarios, including two AI simulations, three cases without run evidence and one reported AI access blocker. The AI-enhanced version is configured; successful live AI execution has not been established. Mock services do not demonstrate persistence in production HCM or ERP systems. Generated test illustrations are not runtime evidence.

No integration archives, credentials, internal service URLs or employer-owned screenshots are included in this initial commit. Only authorized and sanitized material should be added.
