---
description: How binding determines which policies stop acting on matching findings.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Policy binding

The binding decides which policies stop acting on the matching findings.

| Binding                                  | Applies to                                                          | Use when                                                                                                                            |
| ---------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Global (All current and future policies) | Every Application Security policy, including policies created later | No policy should act on the findings, for example a confirmed false positive, or test fixtures that should never block              |
| Selected policies only                   | Only the policies you select                                        | Some policies should still act on the findings, for example periodic issue creation stays on while the pull request block is lifted |

* A global policy exception cannot be detached from a single policy. An approver must change its binding to **Selected policies only** and select every policy that should keep it. Policies created after that are not covered
* When a policy is deleted, it is removed from every policy exception's binding. When a policy is renamed, the binding shows the new name
* Binding a policy exception to more policies takes more findings out of enforcement, and needs no new approval
