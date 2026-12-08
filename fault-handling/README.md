# Fault handling and exception management

Integration: `EmployeeLifecycle_Master`

The design distinguishes business validation failures from technical faults. It uses two scope-level default handlers and a global fault handler to isolate AI errors, capture downstream HCM/ERP errors, and centralize fault reporting.

## Exception handling architecture

```mermaid
flowchart TD
 A[Integration processing] --> B{Failure category}
 B -->|Business validation| C[Map business failure response]
 B -->|AI service fault| D[AI scope default handler]
 D --> E[Assign unavailable response]
 E --> F[Log AI service failure]
 F --> G[Assign document validation status]
 G --> H[Document status gate]
 H -->|Rejected as intended| C
 B -->|HCM or ERP technical fault| I[HCM ERP scope default handler]
 I --> J[AssignHCMERPError]
 J --> K[Log HCMERP Error]
 K --> L[Re-throw fault]
 L --> M[Global fault handler]
 B -->|Other unhandled fault| M
 M --> N[GlobalError]
 N --> O[Log GlobalError]
 O --> P[Notification1]
 P --> Q[Re-throw fault]
```

Conceptual diagram of the configured actions and intended routing; not a runtime trace.

## 1. AI document-processing scope

The default handler contains an Assign action for an AI-unavailable response, `LogAIServiceFailure`, and an Assign action for document validation status. No rethrow is visible in this scope handler.

The intended recovery is to mark AI processing unavailable, record a sanitized diagnostic and set the document status to require review. The downstream document status switch should reject an unvalidated supplied document before HCM/ERP processing. This differs from the normal no-document REST path. Exact assignment values and the downstream condition require verification.

An earlier live AI attempt encountered an outer HTTP 500 with an OCI 404 NotAuthorizedOrNotFound error. The precise resource or authorization cause has not been established. This is a service-access limitation, not evidence of successful AI extraction or successful fault-handler execution.

## 2. Shared HCM/ERP processing scope

| Sequence | Configured action | Responsibility |
| --- | --- | --- |
| 1 | AssignHCMERPError | Capture fault context into variables |
| 2 | Log_HCMERP_Error | Record diagnostic information |
| 3 | Re-throw fault | Propagate the technical fault to the enclosing handler |

This is a shared scope for HCM/ERP processing rather than individually verified scopes for every ERP lifecycle branch. The rethrow is intended to reach the global handler when no intervening handler consumes the fault.

## 3. Global Fault Handler

| Sequence | Configured action | Responsibility |
| --- | --- | --- |
| 1 | GlobalError | Assign global fault context |
| 2 | Log_GlobalError | Record consolidated error information |
| 3 | Notification1 | Attempt to notify the configured support recipient |
| 4 | Re-throw fault | Preserve technical failure propagation |

The notification action is visible in the design. Recipient, subject, body, delivery and final HTTP fault response are not verified. A notification failure could interrupt the handler; isolating notification in its own protected scope is a recommended enhancement, not an observed implementation.

## 4. Business validation failures

| Condition | Intended response |
| --- | --- |
| Employee not found | FAILED with employee-not-found message |
| Missing email | FAILED with mandatory-email message |
| Missing department | FAILED with mandatory-department message |
| Unsupported lifecycle event | FAILED with unsupported-event message |
| Document mismatch or extraction unavailable | Reject the supplied document path and return a review/failure response |
| ERP business rejection | Map the ERP failure response using the status switch |

These are branch-based responses, not necessarily technical faults. In the earlier original-version unsupported-event test, HTTP 200 was returned with application status FAILED. Other branch HTTP status codes and exact messages are not established.

## 5. Error context and logging (design reference)

Suggested context from the earlier design: employee ID, event type, failing system/action, error code, sanitized error message, timestamp and transaction status. Preserve the original fault context when escalating. Read actual fault fields from the OIC expression builder rather than assuming a namespace. Do not log Base64 document content, credentials, personal information or internal connection URLs. These are design recommendations; exact Assign and Logger expressions are not visible in the screenshots.

## 6. Verification scenarios

| Scenario | Expected behavior | Verification status |
| --- | --- | --- |
| Unsupported event | Business failure response | Earlier original-version evidence provided |
| AI authorization/resource fault | Local handler, validation gate blocks ERP for supplied document | Service fault previously encountered; recovery not verified |
| HCM invocation fault | Shared scope assignment and logger, rethrow to global handler | Not tested in supplied evidence |
| ERP invocation fault | Shared scope assignment and logger, rethrow to global handler | Not tested in supplied evidence |
| Global notification | Notification attempted before final rethrow | Configuration visible; delivery unverified |

Test with synthetic data in an authorized environment. No retry or automatic resubmission is claimed; retries for create/update actions should account for idempotency.

## Evidence

Three supplied designer screenshots show the AI default handler, shared HCM/ERP default handler and global handler. They establish the visible action sequence, not the values inside actions or successful runtime behavior. Raw screenshots are not included in this commit.
