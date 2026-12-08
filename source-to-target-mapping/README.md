# Source-to-target mapping (STTM)

Integration: `EmployeeLifecycle_Master`.

[Open the 50-row mapping matrix (CSV)](mapping-summary.csv).

## Mapping stages

- **HCM request:** incoming employeeId to the REST URI template parameter.
- **New hire:** eight HCM response fields map directly to the ERP request; the event type is mapped but its source is outside the screenshot.
- **Transfer and promotion:** reuse the nine-field ERP request design; individual mapper expressions remain unverified.
- **Termination:** map employee details and event type. The intended employment status is INACTIVE; the screenshot does not establish that constant.
- **Response:** promotion status and employee ID from the ERP response, and EventType from the variable. The message mapping source is cropped. Failure responses are documented as designed examples.
- **AI:** incoming documentBase64 maps to OCI Document Understanding request document data. The extraction workflow is designed to read pages and lines, identify the employee ID and event type, and compare with request values.

## Department lookup (design reference)

Lookup: `EmployeeOnboarding_Department`.

| Source_Department | Target_Department |
| --- | --- |
| IT | Information Technology |
| HR | Human Resources |
| FIN | Finance |
| SALES | Sales |
| OPS | Operations |

The lookup values are from the earlier design, not the current mapper screenshots. The NEW_HIRE mapper visibly uses HCM department directly. Verify the use of the ERPDepartment variable before claiming normalization is applied.

## Evidence status

- Observed: visible mapper connection, not proof of deployment.
- Partial: source field or expression is cropped or collapsed.
- Designed: reconstructed from the earlier design, not verified by this screenshot set.
- Proposed: recommended improvement, not current implementation.

The five screenshots cover HCM request (S1), new hire (S2), termination (S3), promotion response (S4) and AI request (S5). They show unsaved changes. Raw screenshots containing environment details have not been committed.

## Review points

1. If document-only processing is supported, map the validated/resolved EmployeeId and EventType variables consistently rather than the original request values.
2. Confirm termination status is set to INACTIVE rather than passed through from HCM.
3. Verify lookup mapping, branch-specific failure responses and all other event mappings.
4. Successful live AI extraction is not yet established. No environment-specific OCI region, compartment or credential values are included.
