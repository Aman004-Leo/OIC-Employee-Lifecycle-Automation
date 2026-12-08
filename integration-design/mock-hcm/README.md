# Mock HCM — HCM Employee API

The HCM Employee API (1.0.0) simulates an employee directory for the master orchestration. It lets the integration exercise HCM retrieval and validation without access to a live HCM application.

## Workflow

```mermaid
flowchart TD
 A[MockHCMEmployeeAPI trigger] --> B{Employee ID}
 B -->|EMP1001| C[Assignments1]
 B -->|EMP1002| D[Assignments2]
 B -->|EMP1003| E[Assignments3]
 B -->|Otherwise| F[Assignments4]
 C --> G[Response mapping]
 D --> G
 E --> G
 F --> G
```

The four routes and their Assign and Map actions are visible in the design. The GET endpoint `/employee/{employeeId}` is confirmed by the master invoke configuration.

## Data contract

The earlier design uses synthetic employee fixtures for EMP1001, EMP1002 and EMP1003 and a not-found fallback for other IDs. The intended response fields are employeeId, employeeName, email, department, job, managerId, location and employmentStatus. See the [synthetic response example](../../api-payloads/mock-hcm-response.example.json). Exact fixture assignments and the fallback schema remain unverified.

This mock returns predefined employee details; it is not connected to an authoritative HCM database.
