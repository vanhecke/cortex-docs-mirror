# Reference B: Policy binding

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy exceptions > AppSec policy exception references > Reference B: Policy binding
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/appsec-policy-exception-references/reference-b-policy-binding
Products: cortex-cloud, appsec
Summary: How binding determines which policies stop acting on matching findings.
The binding decides which policies stop acting on the matching findings.

| Binding | Applies to | Use when |
| --- | --- | --- |
| Global (All current and future policies) | Every Application Security policy, including policies created later | No policy should act on the findings, for example a confirmed false positive, or test fixtures that should never block |
| Selected policies only | Only the policies you select | Some policies should still act on the findings, for example periodic issue creation stays on while the pull request block is lifted |

* A global policy exception cannot be detached from a single policy. An approver must change its binding to **Selected policies only** and select every policy that should keep it. Policies created after that are not covered
* When a policy is deleted, it is removed from every policy exception's binding. When a policy is renamed, the binding shows the new name
* Binding a policy exception to more policies takes more findings out of enforcement, and needs no new approval
