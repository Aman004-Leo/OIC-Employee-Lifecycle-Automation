# Mock ERP — employee lifecycle service

The mock ERP service simulates employee creation, transfer, promotion and termination for `EmployeeLifecycle_Master`.

## Workflow

```mermaid
flowchart TD
 A[MockERPTrigger] --> B[AssignERPVariables]
 B --> C{Lifecycle event}
 C -->|TRANSFER| D[TransferEmployee]
 C -->|NEW_HIRE| E[CreateEmployee]
 C -->|PROMOTION| F[PromoteEmployee]
 C -->|TERMINATION| G[TerminateEmployee]
 C -->|Otherwise| H[InvalidEvent]
 D --> I[Map MockERPTrigger response]
 E --> I
 F --> I
 G --> I
 H --> I
```

The trigger, variable assignment, five routes and common response mapper are visible in the supplied design. The master new-hire invoke is confirmed as POST `/erp/employees`.

## Intended behavior

| Event | Simulated operation |
| --- | --- |
| NEW_HIRE | Create employee |
| TRANSFER | Update employee organizational details |
| PROMOTION | Update employee designation |
| TERMINATION | Deactivate employee |
| Otherwise | Return an unsupported-event response |

The earlier response design includes status, employeeId, erpEmployeeId and message; see the [illustrative response](../../api-payloads/mock-erp-response.example.json). Exact mapper values remain unverified. This mock uses Assign and Map actions to simulate results and does not demonstrate persistence in a production ERP.
