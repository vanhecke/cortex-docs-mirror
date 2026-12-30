# Manage CI/CD policies

Path: Cortex Cloud Application Security > Software supply chain security > Governance and enforcement > CI/CD Policies > Manage CI/CD policies
Source: https://cortex-docs.paloaltonetworks.com/application-security/software-supply-chain-security/governance-and-enforcement/cicd-policies/manage-cicd-policies
Products: cortex-cloud, appsec
Summary: Edit and maintain custom CI/CD policies.
Manage your custom CI/CD policies to maintain an effective application security posture and adapt your security rules to evolving threats and requirements.

To manage policies, right-click on a policy in the table or select a policy and then select the menu in the side panel. The following actions are available:

*   **Edit policy**: Redirects to the policy wizard, allowing you to modify the policy

    > **Note:**
> NoteYou cannot edit out-of-the-box (OOTB) policies.

*   **Duplicate policy**: Clone OOTB policies as templates for creating custom policies. When this option is selected, the policy wizard is displayed with the original policy configurations, allowing you to modify them as required

    > **Note:**
> NoteThe duplicated policy will include the word "clone" in its name and must be renamed.

* **Disable policy**: Deactivate the policy without deleting it. Future scans will not trigger the policy, but existing issues detected by the policy will persist. Bulk actions are supported, allowing you to disable multiple policies simultaneously
* **Delete policy**: Permanently remove the policy from your environment. Issues detected by the policy will persist. Bulk deletions are supported
