# Reference A: Policy exception lifecycle

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy exceptions > AppSec policy exception references > Reference A: Policy exception lifecycle
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/appsec-policy-exception-references/reference-a-policy-exception-lifecycle
Products: cortex-cloud, appsec
Summary: Policy exception statuses and when an exception applies to findings.
A policy exception is always **Pending Approval**, **Approved**, or **Rejected**. Only approved policy exceptions that have not expired apply to findings.

| From | To | How |
| --- | --- | --- |
| New | Approved | Created by a holder of the **Approval** permission |
| New | Pending Approval | Created by anyone else |
| Pending Approval | Approved | An approver approves. A comment is optional |
| Pending Approval | Rejected | An approver rejects. A comment is required |
| Approved | Rejected | An approver rejects to suspend the policy exception. A comment is required |
| Rejected | Approved | An approver approves again |

* **Expiry is not a status**. An approved policy exception whose end date has passed stays **Approved** but stops applying. A policy exception with no end date applies until it is rejected or deleted
* **Editing does not change the status**. An edit to an approved policy exception takes effect at the next scan without going back to **Pending Approval**. Only holders of the **Approval** permission can edit an approved policy exception
* Rejection is reversible. To pause a policy exception and keep its record, reject it. Approve it again to restore it
* **Deletion is permanent.** Deleting removes the policy exception and its record. Matching findings are enforced again from the next scan
