---
description: Lift policy enforcement for known, evaluated risks while detection continues.
tags:
  - cortex-cloud
  - appsec
---

# AppSec policy exceptions

Policy exceptions let you lift enforcement for known, evaluated risks. An approved policy exception stops Application Security policies from acting on matching findings: the findings no longer block pull requests, fail CI builds, or create issues. Detection continues, and the findings stay in finding inventories.

You can manage policy exceptions in three ways:

* On the **Posture Policy Exception** page, where policy exceptions are created, reviewed, and retired
* In the **Exceptions** step of the policy wizard, where approved policy exceptions are attached to a policy
* Through the public API, for automation

### Prerequisites

| Prerequisite        | Description                                                                                                                                                                            |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| License             | Cortex Cloud Security, Cortex XSIAM, or both as the baseline license, plus the Application Security add-on                                                                             |
| View permission     | Open the **Posture Policy Exception** page and inspect policy exceptions                                                                                                               |
| Edit permission     | Everything **View** grants. Create policy exceptions, edit your own policy exceptions while they are **Pending Approval**, and attach or detach policy exceptions in the policy wizard |
| Approval permission | Everything **Edit** grants. Approve, reject, and delete any policy exception, and edit any policy exception that is **Pending Approval** or **Approved**                               |

{% hint style="warning" %}
#### Important

Policy exceptions created by a holder of the **Approval** permission are approved at creation, with no second review. Independent review exists only when the creator does not hold **Approval**.
{% endhint %}

### Core concepts

* **Lifecycle**: A policy exception is **Pending Approval**, **Approved**, or **Rejected**. Editing an approved policy exception does not change its status. See [reference-a-policy-exception-lifecycle](appsec-policy-exceptions/appsec-policy-exception-references/reference-a-policy-exception-lifecycle "mention")
* **Policy binding**: A policy exception applies to all current and future policies (global), or only to selected policies. See [reference-b-policy-binding](appsec-policy-exceptions/appsec-policy-exception-references/reference-b-policy-binding "mention")
* **Suppression logic**: An action is suppressed only when every policy that matches the finding has an active policy exception. A finding often matches several policies, for example one that blocks critical severity and another that blocks a specific repository. If the policy exception is not bound to every matching policy, the remaining policies still act. See [reference-c-how-suppression-is-decided](appsec-policy-exceptions/appsec-policy-exception-references/reference-c-how-suppression-is-decided "mention")
* **Conditions and scope**: Conditions select the findings the policy exception matches. Scope limits it to asset groups, within the access of the user who last saved it. See [reference-d-conditions-and-scope](appsec-policy-exceptions/appsec-policy-exception-references/reference-d-conditions-and-scope "mention")
* **Existing issues**: Approving a policy exception can resolve open issues for matching findings at the next periodic scan. See [reference-e-existing-issues](appsec-policy-exceptions/appsec-policy-exception-references/reference-e-existing-issues "mention")

### Next steps

* [policy-exceptions-workflow](appsec-policy-exceptions/policy-exceptions-workflow "mention")
* [manage-policy-exceptions-through-the-api](appsec-policy-exceptions/manage-policy-exceptions-through-the-api "mention")
* [appsec-policy-exception-references](appsec-policy-exceptions/appsec-policy-exception-references "mention")
* [troubleshooting](appsec-policy-exceptions/troubleshooting "mention")
