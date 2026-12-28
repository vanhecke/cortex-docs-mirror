---
description: Policy and policy exception actions recorded in the Management Audit Logs.
tags:
  - cortex-cloud
  - appsec
---

# Reference I: Audit logging

All policy and policy exception actions are recorded in the **Management Audit Logs**:

| Action                              | Audit Log Entry                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------- |
| **Create Policy**                   | Records the policy name, type, and creating user                                  |
| **Edit Policy**                     | Records the modified fields and the editing user                                  |
| **Delete Policy**                   | Records the policy name and the deleting user                                     |
| **Enable/Disable Policy**           | Records the status change and the user who performed the action                   |
| **Edit Policy Exception**           | Records a summary of the changed fields and the editing user                      |
| **Approve/Reject Policy Exception** | Records the decision, the reviewer, and the decision comment                      |
| **Delete Policy Exception**         | Records the exception rule name and the deleting user                             |
| **Attach/Detach Policy Exception**  | Records the exception rules attached to or detached from the policy, and the user |

Navigate to **Settings** → **Configurations** → **Management** → **Audit Logs** to review policy audit entries.
