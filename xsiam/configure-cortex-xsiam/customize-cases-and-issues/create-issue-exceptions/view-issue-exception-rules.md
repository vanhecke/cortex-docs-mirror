---
description: >-
  View Cortex XSIAM issue exception rules, approval status, affected issues,
  expiration dates, and workflow details.
tags:
  - cortex-xsiam
---

# View issue exception rules

View Cortex XSIAM issue exception rules on the **Issue Exception & Exclusion** page. Review rule status, affected issues, approvers, expiration dates, and approval workflow details.

The navigation path depends on your RBAC permissions and tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**
* **Settings** → **Exception Configurations**

### Exception Rules field descriptions

The table below describes each field in the Exception Rules table.

<table><thead><tr><th width="224">Field</th><th>Description</th></tr></thead><tbody><tr><td>Approver Email</td><td>Email address of the approver.</td></tr><tr><td>Approver Name</td><td>Name of the approver.</td></tr><tr><td>Backward Scan Status</td><td><p>Processing status of the exception rule. It indicates whether or not the exception has taken effect.</p><p>Possible values include:</p><ul><li>Pending: the system has not started excepting issues.</li><li>In progress: the system is actively updating the issues.</li><li>Failed: issue exception failed</li><li>Done: all affected issues have been marked as excepted</li></ul></td></tr><tr><td>Decision Justification</td><td>Justification provided by the approver for approving or rejection the exception rule request.</td></tr><tr><td>Exception ID</td><td>Unique ID for the exception rule.</td></tr><tr><td>Expiration Date</td><td>Date the exception expires. This is the Exception End Date that was specified when the exception rule was created.</td></tr><tr><td>External Exception ID</td><td>Optional reference provided when the rule was created.</td></tr><tr><td>Impacted Issues</td><td>Number of issues impacted by the exception request.</td></tr><tr><td>Justification</td><td>Description of the business justification for this exception.</td></tr><tr><td>Justification Category</td><td>High-level category of the business justification.</td></tr><tr><td>Name</td><td>Name of the rule.</td></tr><tr><td>Requestor Email</td><td>Email address of the person who created the exception rule.</td></tr><tr><td>Requestor Name</td><td>Name of the person who created the exception rule.</td></tr><tr><td>Rule</td><td>The issue ID or other issue identifiers used to define which issues the exception applies to.</td></tr><tr><td>Status</td><td>The current workflow status for the rule. Refer to the Exception Rule status descriptions table for a description of each status.</td></tr></tbody></table>

### Issue exception rule status descriptions

The following table describes issue exception rule status values.

| Status           | Description                                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Approved         | The rule has been approved and is active.                                                                                                                    |
| Disabled         | The rule has been manually disabled.                                                                                                                         |
| Expired          | The Exception End Date for the rule has passed.                                                                                                              |
| No Decision Made | The approver did not respond to the issue exception rule request within seven days, so the request timed out.                                                |
| Pending Decision | The issue exception rule request was sent to the approver. The approver has not yet responded but the request is still within the seven-day response window. |
| Rejected         | The approver rejected the issue exception rule request.                                                                                                      |
| Self Approved    | The rule was created when the Exceptions Require Approval setting was toggled “off”.                                                                         |

<br>
