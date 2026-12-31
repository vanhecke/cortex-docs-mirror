# Policy exceptions workflow
> Create, approve, verify, and review policy exceptions.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/policy-exceptions-workflow

### Policy exception workflow

```mermaid
flowchart LR
    A[Practitioner creates policy exception] --> B{Creator holds Approval?}
    B -->|Yes| D[Approved - applies at next scan]
    B -->|No| C[Pending Approval]
    C --> E[Approver previews matched findings, then approves or rejects]
    E -->|Approve| D
    E -->|Reject| F[Rejected - does not apply]
    D --> G[Verify on the next scan]
    D --> H[Review, expire, or delete]
```

### Create a policy exception

**Prerequisites:** The **Edit** permission.

1.  Select **Settings** → **Exception Management** → **Posture Policy Exception** → **+ Add Exception**.

    The **Exception rule** wizard opens.
2. On the **Details** step:
   1. Enter a **Name**. The name must be unique, ignoring case, and can be up to 200 characters.
   2. (Optional) Set an **Exception end date**. The date must be in the future. Leave the field empty for a policy exception that never expires.
   3. Enter a **Description** of up to 2,000 characters.
   4. Select a **Reason** category:
      * **Accepted Risk**: The business has formally decided not to remediate the findings
      * **Vendor Dependency**: The fix depends on a third-party release. Set an end date
      * **Planned Remediation**: A fix is scheduled. Set the end date to the planned delivery date
      * **Compensating Control**: Another control, such as a WAF rule or network isolation, mitigates the findings
      * **False Positive**: The findings are incorrect
      * **Other**: None of the categories fit. Explain the reason in the description
   5. Select **Next**.
3. On the **Apply to policies** step:
   1. Select **Global (All current and future policies)** or **Selected policies only**.
   2. For **Selected policies only**, select at least one policy in the grid. The grid shows enabled policies by default.
   3. Select **Next**.
4. On the **Conditions** step:
   1. Select one or more finding types, and build the conditions that identify the findings the policy exception covers. Add **OR** groups to combine finding types that need type-specific filters. See [reference-d-conditions-and-scope](appsec-policy-exception-references/reference-d-conditions-and-scope.md).
   2. Select **Next**.
5.  On the **Scope** step:

    1. Select one or more asset groups, or leave the selection empty to apply the policy exception to all assets within your access.
    2. Select **Next**.

    **Note**: The scope is fixed to your scope-based access (SBAC) when you save. Later changes to your access do not update the policy exception.
6. On the **Review** step:
   1. Review the existing findings that match the policy exception. Use the filters to confirm that it covers only the intended findings.
   2. Select **Create rule**.

**Result:** The policy exception appears on the **Posture Policy Exception** page. A policy exception created by an approver is **Approved** and applies from the next scan of each bound policy. Any other policy exception is **Pending Approval** and does not apply until an approver acts.

### Approve or reject a policy exception

**Prerequisites:** The **Approval** permission.

1. On the **Posture Policy Exception** page, filter by **Status** to show **Pending Approval** policy exceptions.
2. Preview the impact of each policy exception before you decide. Select **Edit** from the row actions menu, and open the **Review** step to see the **Matched Findings** grid.
   * Do not save while you preview another user's policy exception. Saving changes its scope to your access. See [reference-d-conditions-and-scope](appsec-policy-exception-references/reference-d-conditions-and-scope.md)
   * The preview reflects your access, not the creator's. A policy exception with no asset group in its scope covers every asset the last saver could see, which can be wider than your preview shows. Ask the creator to add an asset group before you approve
3. Select the row to open the side panel, and select **Approve** or **Reject**. To act on several policy exceptions, select them and use the bulk action. A bulk action covers up to 100 policy exceptions. Policy exceptions already in the target status are excluded, and the dialog states how many are affected.
4. Read the **Approve exception rule?** dialog.
5. Add a decision comment. The comment is optional for **Approve** and required for **Reject**.
6. Select **Approve** or **Reject**.

**Result:** An approved policy exception applies to matching findings from the next scan. A rejected policy exception does not apply. The decision, the reviewer, and the comment are recorded in the audit log.

### Verify that a policy exception takes effect

Approval changes the status immediately. Policy behavior changes at the next scan that evaluates the bound policies.

1. Trigger the scan where the finding was enforced:
   * **Pull request**: Re-run the failed pull request check, or push a new commit to the pull request
   * **CI**: Re-run the pipeline that failed
   * **Issues**: Wait for the next periodic scan. Confirm that a periodic scan completed after the approval time. See [scan-health](../../../code-security/application-security-scans-management/manage-scans-through-the-tenant-ui/scan-health.md)
2. Confirm the outcome:
   * The pull request check or CI step passes for the matching finding
   * No new issue is created for the matching finding
3. If enforcement persists, check the following:
   * The policy exception is **Approved**, and its end date has not passed
   * The conditions match the finding in the **Review** step
   * Each filter applies to the finding's surface, code or image. See [reference-d-conditions-and-scope](appsec-policy-exception-references/reference-d-conditions-and-scope.md)
   * The finding's asset is within the **Scope**
   * No second policy also matches the finding. See [reference-c-how-suppression-is-decided](appsec-policy-exception-references/reference-c-how-suppression-is-decided.md)

### Edit or delete a policy exception

* **Edit**: Select **Edit** from the row actions menu to reopen the wizard with the saved values.
  * The creator can edit a policy exception while it is **Pending Approval**. Holders of the **Approval** permission can edit a policy exception that is **Pending Approval** or **Approved**
  * Editing does not change the status. An approver's edit to an **Approved** policy exception applies from the next scan
  * The audit log records each edit with a summary of what changed
* **Delete**: Select **Delete** from the row actions menu, and select **Delete rule**. In the console, only holders of the **Approval** permission can delete policy exceptions. \[UNCONFIRMED] Bulk delete covers up to 100 policy exceptions

**Danger:**
#### Caution

Deleting a policy exception makes matching findings enforceable again from the next scan. Issues can be created or updated, and pull request and CI blocking resumes. To pause a policy exception and keep its record, reject it instead.

### Attach policy exceptions in the policy wizard

**Prerequisites:** The **Edit** permission. Each attach and detach is recorded in the audit log.

The policy wizard attaches existing, approved policy exceptions only. Create the policy exception on the **Posture Policy Exception** page and get it approved first.

1. Select **Modules** → **Application Security** → **AppSec Policies**, and create or edit a policy.
2. On the **Exceptions** step, which follows **Triggers & Actions**, select the policy exceptions to bind to the policy:
   * Approved policy exceptions with **Selected policies only** binding can be selected
   * Global policy exceptions appear selected and cannot be cleared. They already apply to every policy. To stop a global policy exception from applying to one policy, an approver must change its binding to **Selected policies only** and select every policy that should keep it. Policies created after that are not covered
   * Pending and rejected policy exceptions are not listed. If no approved policy exceptions exist, the step shows **No Exceptions Found** and **Only approved exception rules can be attached to a policy**
3. Select **Next**, and save the policy. Saving fails if an attached policy exception has expired.

When you select a policy in the **AppSec Policies** table, the side panel shows an **Exceptions** section with the policy exceptions in effect for that policy: approved, unexpired policy exceptions attached to it, plus approved, unexpired global policy exceptions. The section is hidden when none apply. Select **View all** to open the **Posture Policy Exception** page filtered to the policy exceptions bound to the policy in any status, plus approved, unexpired global policy exceptions.

For the full policy wizard, see [create-a-policy](../tenant-ui-workflow/create-a-policy.md).
