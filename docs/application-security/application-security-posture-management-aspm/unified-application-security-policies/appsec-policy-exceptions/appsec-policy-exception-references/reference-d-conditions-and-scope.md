# Reference D: Conditions and scope

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy exceptions > AppSec policy exception references > Reference D: Conditions and scope
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/appsec-policy-exception-references/reference-d-conditions-and-scope
Products: cortex-cloud, appsec
Summary: Conditions and scope that select the findings a policy exception matches.
Conditions select the findings the policy exception matches.

* A policy exception needs at least one condition
* Within a condition group, filters combine with **AND**. Separate groups combine with **OR**
* When a group has several finding types, only the filters they share are available. To use a filter specific to one finding type, put that type in its own **OR** group
* Take exact values, such as the detection rule, CVE ID, or package name, from the finding or issue you are targeting
* Each filter applies to code findings, container image findings, or both. A filter does not match findings outside the surface it applies to. Before you save, use the **Review** step to confirm that the matched findings include every surface you intend to cover

Scope limits the policy exception to one or more asset groups.

* With asset groups selected, the policy exception applies to assets in those groups, within the access of the user who last saved it
* With no asset group selected, the policy exception applies to every asset the user who last saved it could see

> **Warning:** #### Important
>
> **Warning:** A policy exception's scope is fixed to the scope-based access (SBAC) of the user who last saved it, and is recorded again on every save from the console or the API. If that user's access changes later, the policy exception does not update. When an approver edits and saves another user's policy exception, its scope changes to the approver's access. Check the **Scope** step whenever you save another user's policy exception.

The **Review** step preview does not apply the last saver's access. For a policy exception with no asset group, the preview cannot show everything the policy exception covers.
