---
description: Symptoms, causes, and fixes for policy exception problems, plus limitations.
tags:
  - cortex-cloud
  - appsec
---

# Troubleshooting

| Symptom                                                                                                                                                                                                                | Cause                                                                                                                                       | Resolution                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Add Exception** on the **Posture Policy Exception** page opens **Create Issue Exception Rule**, with a **Form** step, an approver field, and a required end date, instead of the five-step **Exception rule** wizard | The tenant is not yet on the release that includes policy exceptions. The wizard that opens creates issue exceptions, not policy exceptions | Do not use that wizard to create a policy exception. Wait for the tenant upgrade, or contact your Cortex Cloud administrator |
| **Next** is disabled on the **Apply to policies** step                                                                                                                                                                 | **Selected policies only** is selected with no policy selected                                                                              | Select at least one policy, or select **Global (All current and future policies)**                                           |
| Enforcement persists after approval                                                                                                                                                                                    | The next scan has not run, the conditions do not match, or a second policy also matches the finding                                         | Follow the checks in Verify that a policy exception takes effect                                                             |

### Limitations

* Policy exceptions do not suppress detection. Matching findings remain in finding inventories
* Some condition filters apply to code findings only, and others to image findings only. A filter does not match findings outside the surface it applies to
* The **Posture Policy Exception** page does not show how many findings each policy exception matches
* The console does not warn that **Selected policies only** policy exceptions, and policy exceptions with an end date, can also resolve existing issues
