# OIC Employee Lifecycle Automation

A portfolio project demonstrating REST-based employee lifecycle orchestration using Oracle Integration Cloud (OIC) Gen 3 and mock HCM and ERP services.

## Overview

The master integration routes employee lifecycle events (new hire, transfer, promotion and termination), retrieves employee information from a mock HCM service, validates the data and maps it to a mock ERP service. An optional intelligent document processing prototype uses OCI Document Understanding to extract employee identifiers and lifecycle events.

## Technology

- Oracle Integration Cloud Gen 3
- REST adapters and JSON payloads
- Data mapping, Switch, Assign, For Each and Scope actions
- OCI Document Understanding (prototype)
- Scope-level fault handling and logging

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
- Mock HCM and Mock ERP documentation: pending review
- Adapter configuration, mappings, fault handling, API examples and testing documentation: pending review

## Implementation status and limitations

The original master integration has user-provided execution evidence for new hire, promotion, termination and unsupported event handling. The AI-enhanced version is configured; successful live AI execution has not been established. Mock services do not demonstrate persistence in production HCM or ERP systems. Generated test illustrations are not runtime evidence.

No integration archives, credentials, internal service URLs or employer-owned screenshots are included in this initial commit. Only authorized and sanitized material should be added.
