---
description: Edit and maintain custom CI/CD policies.
tags:
  - cortex-cloud
  - appsec
---

# Manage CI/CD policies

Manage your custom CI/CD policies to maintain an effective application security posture and adapt your security rules to evolving threats and requirements.

To manage policies, right-click on a policy in the table or select a policy and then select the menu in the side panel. The following actions are available:

*   **Edit policy**: Redirects to the policy wizard, allowing you to modify the policy

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>You cannot edit out-of-the-box (OOTB) policies.</p></div>
*   **Duplicate policy**: Clone OOTB policies as templates for creating custom policies. When this option is selected, the policy wizard is displayed with the original policy configurations, allowing you to modify them as required

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>The duplicated policy will include the word "clone" in its name and must be renamed.</p></div>
* **Disable policy**: Deactivate the policy without deleting it. Future scans will not trigger the policy, but existing issues detected by the policy will persist. Bulk actions are supported, allowing you to disable multiple policies simultaneously
* **Delete policy**: Permanently remove the policy from your environment. Issues detected by the policy will persist. Bulk deletions are supported
