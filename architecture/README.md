# Architecture overview

![Logical integration architecture](employee-lifecycle-architecture.svg)

The diagram is a conceptual view of the configured master integration and its intended validation behavior, not a runtime trace. The mock HCM and ERP are separate REST integrations; neither represents a live production application.

## Request and response boundaries

| Source | Target | Contract |
| --- | --- | --- |
| HR-facing caller | EmployeeLifecycle_Master | POST JSON with employeeId and eventType; designed optional documentBase64 |
| Master | OCI Document Understanding | Native pretrained text extraction action with designed inline Base64 input |
| Master | Mock HCM | GET with employeeId URI parameter |
| Master | Mock ERP | POST mapped employee details and lifecycle event |
| Master | Caller | JSON status, employeeId, eventType, message; technical fault path may propagate an error |

The standard REST path does not require AI processing in the intended design. Document validation should gate downstream changes when a document is supplied. The AI service is a prototype with live execution unverified.

For detailed actions, see the [master design](../integration-design/master-integration/README.md), [technical design](../documentation/technical-design.md) and [fault handling](../fault-handling/README.md).
