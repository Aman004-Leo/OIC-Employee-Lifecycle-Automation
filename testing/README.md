# Testing and verification

Integration: `EmployeeLifecycle_Master` (1.0.0).

[Field-level test matrix (CSV)](test-cases.csv)

## Evidence summary

| Status | Count |
| --- | ---: |
| Passed (user-provided original-version run screenshots) | 4 |
| Simulated only | 2 |
| Not evidenced | 3 |
| Blocked by reported AI access issue | 1 |
| Total scenarios | 10 |

These counts describe the documented scenario inventory, not coverage of deployed code. The four passed cases are based on user-supplied original-version screenshots, not independently rerun by the documentation author.

## Observed outcomes

| Case | Input | HTTP | Application status | Message |
| --- | --- | --- | --- | --- |
| TC01 | EMP1001 / NEW_HIRE | 200 | SUCCESS | Employee created successfully in ERP |
| TC03 | EMP1001 / PROMOTION | 200 | SUCCESS | Employee designation updated successfully |
| TC04 | EMP1001 / TERMINATION | 200 | SUCCESS | Employee deactivated successfully in ERP |
| TC06 | EMP9999 / empty event | 200 | FAILED | Unsupported lifecycle event |

TC01 also shows the mapped mock ERP request with employee details and department IT. TC04 shows the termination route and invoke; the outbound INACTIVE value is not visible. TC03 shows final mapping and reply. TC06 is a passed negative test for unsupported events, not an isolated invalid-employee test. HTTP 200 can carry an application-level FAILED status.

## AI scenarios

Two generated UI illustrations were supplied for document matching and mismatch. They are simulations, not actual OIC runs, and contain example fields such as documentName and aiValidation that are not established in the designed documentBase64 request contract. They are excluded from the passed count and are not committed as screenshots. Expected behavior is documented using the designed Base64 request contract. A previously reported OCI NotAuthorizedOrNotFound error prevented live AI validation; exact cause and recovery remain unverified.

## Reproduction

1. Configure and activate the mock HCM and ERP services and master integration in an authorized environment.
2. Use the [API examples](../api-payloads/README.md) with synthetic input and run each case through the REST trigger.
3. Capture HTTP response, application status, and relevant sanitized activity-stream steps.
4. For AI cases, encode an actual synthetic PDF as Base64 and configure authorized OCI access. Test matching and mismatching fields separately. Verify rejected documents do not reach ERP.
5. For controlled downstream faults, check shared scope and global handlers, including notification attempt and final fault propagation.
6. Record actual outcomes separately from expected results; do not infer production persistence from mock replies.

## Evidence retention

Raw run screenshots are not committed because some include environment identifiers, instance identifiers and employee-like data. No generated screenshots are represented as execution evidence. Only authorized, sanitized material should be published.
