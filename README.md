# OIC Employee Lifecycle Automation

**Oracle Integration Cloud Gen 3 | REST orchestration | HCM-to-ERP integration | Intelligent document processing prototype**

A personal technical portfolio demonstrating how employee lifecycle requests can be orchestrated across mock HCM and ERP applications using a common REST interface, structured data mapping, validation and centralized exception handling.

## Project at a glance

| Attribute | Description |
| --- | --- |
| Master integration | `EmployeeLifecycle_Master` |
| Pattern | Application-driven REST request/reply |
| Lifecycle events | NEW_HIRE, TRANSFER, PROMOTION, TERMINATION |
| Downstream services | Mock HCM and mock ERP |
| AI feature | OCI Document Understanding — document text extraction prototype |
| Mapping inventory | 50 field-level records |
| Test inventory | 10 scenarios; four passed original-version response-level tests |

## Business problem and solution

Employee lifecycle changes often need consistent employee data across multiple enterprise applications. This project demonstrates a central integration that receives an event, retrieves employee details, validates input, maps the relevant data and routes the request to a mock ERP service. An optional document-assisted path is designed to extract employee ID and event type from a supporting HR PDF.

The approach is intended to reduce manual re-entry, standardize data exchange and improve troubleshooting. These are design benefits, not measured production savings.

## Architecture

![Logical employee lifecycle architecture](architecture/employee-lifecycle-architecture.svg)

The diagram shows the logical design and intended validation behavior. See the [architecture overview](architecture/README.md) for API boundaries.

## Key capabilities

- REST-based employee retrieval and event-driven routing across four lifecycle branches.
- Field-level HCM-to-ERP mapping, response mapping and a documented department lookup design.
- Employee existence, email, department and unsupported-event validation paths.
- Optional AI-assisted extraction of text from HR documents and field comparison.
- AI-local fault handling, shared HCM/ERP fault propagation and global logging/notification.
- Synthetic API payloads, mapping matrix and reproducible test scenarios.

## Why OCI Document Understanding?

The `AI_ExtractEmployeeDocument` action uses the native OCI Document Understanding service with a pre-trained model category. The intended text extraction design maps a Base64-encoded PDF to the action, iterates over the returned pages and lines, extracts the employee ID and lifecycle event and compares them with request values. This can reduce manual transcription and support consistent input validation.

A supplied document that cannot be validated should be rejected before downstream operations. This is the intended design; the exact gate and resolved-variable mappings still require verification. Text extraction and field matching do not authenticate a document or authorize an employment change. Successful live AI execution remains unverified due to a reported OCI access/resource error.

## Technology stack

| Area | Technologies and actions |
| --- | --- |
| Integration | Oracle Integration Cloud Gen 3 |
| Connectivity | REST adapters, HTTP, JSON, URI template parameters |
| Orchestration | Assign, Switch, Scope, For Each |
| Transformation | OIC Mapper, department lookup design |
| AI | OCI Document Understanding, Base64 document input design |
| Error management | Scope/default handlers, global handler, Logger, Notification, Re-throw Fault |
| Testing | OIC Run interface, activity stream, structured test matrix |

## API example

Designed relative endpoint: `POST /employee/lifecycle`

Request:

```json
{
  "employeeId": "EMP1001",
  "eventType": "NEW_HIRE"
}
```

Observed original-version response:

```json
{
  "status": "SUCCESS",
  "employeeId": "EMP1001",
  "eventType": "NEW_HIRE",
  "message": "Employee created successfully in ERP"
}
```

The response was returned by the mock orchestration with HTTP 200. It does not establish persistent ERP creation. See [API payloads](api-payloads/README.md) for synthetic contracts and the document-assisted request example.

## Testing status

| Scenario status | Count |
| --- | ---: |
| Passed — original-version response evidence | 4 |
| Simulated AI examples | 2 |
| No run evidence supplied | 3 |
| Blocked by reported AI access issue | 1 |
| Total documented scenarios | 10 |

Passed cases: new hire, promotion, termination and unsupported-event handling (negative test). The original-version tests were reviewed from user-provided screenshots, not independently rerun. Transfer, isolated invalid employee and technical-fault execution remain unevidenced. AI simulations are not runtime evidence.

[Testing summary](testing/README.md) · [Test case matrix (CSV)](testing/test-cases.csv)

## Repository guide

| Section | Contents |
| --- | --- |
| [Technical design](documentation/technical-design.md) | Consolidated end-to-end technical explanation |
| [Architecture](architecture/README.md) | Logical diagram and system boundaries |
| [Master integration](integration-design/master-integration/README.md) | Configured actions and lifecycle orchestration |
| [Mock HCM](integration-design/mock-hcm/README.md) | Employee retrieval simulation |
| [Mock ERP](integration-design/mock-erp/README.md) | Lifecycle response simulation |
| [Adapter configuration](adapter-configuration/README.md) | REST and native AI action settings |
| [Source-to-target mapping](source-to-target-mapping/README.md) | 50-row mapping matrix and evidence notes |
| [Fault handling](fault-handling/README.md) | Scope/global error management |
| [API payloads](api-payloads/README.md) | JSON examples |
| [Testing](testing/README.md) | Expected and observed outcomes |
| [Deployment guide](documentation/deployment-guide.md) | Manual reconstruction and testing |
| [Known limitations](documentation/known-limitations.md) | Verification backlog and production considerations |
| [Changelog](CHANGELOG.md) | Documentation baseline history |

## Reproduce the design

Use an authorized OIC Gen 3 development environment. Configure and activate the mock services first, configure the master and its authorized connections, then validate and test the REST and optional AI paths. Start with the [deployment guide](documentation/deployment-guide.md).

This repository is documentation-based, not an importable or production-ready OIC application. Integration archives, credentials, internal URLs, unredacted employer-environment screenshots and generated run illustrations are intentionally excluded. Selected sanitized designer screenshots are available in the [master integration documentation](integration-design/master-integration/README.md). Mock services do not demonstrate persistent production transactions. Publication requires the owner's confirmation that all included material is authorized for sharing.
