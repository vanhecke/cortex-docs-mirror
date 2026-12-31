# Resolution actions
> Use the Resolution tab to see all resolution actions to remediate and close issues in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/resolution-actions, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/resolution-actions, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/resolution-actions, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/resolution-actions, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/resolution-actions

The **Resolution** tab provides a consolidated view of all remediation actions, including recommended playbooks, and pending, in progress, and completed actions.

[only XSIAM XDR AGENTIX]

While actions are issue-specific, they sync automatically to the Resolution Center for the linked case. You can run actions in the **Resolution** tab for a specific issue, or use the case **Resolution Center** to apply resolutions to multiple issues. For more information, see [Resolution Center](../analyze-and-resolve-cases/resolve-the-case/resolution-center.md).

[/only]

[only CLOUD-PM CLOUD-RT]

While actions are issue-specific, they sync automatically to the Resolution Center for the linked case. You can run actions in the **Resolution** tab for a specific issue, or use the case **Resolution Center** to apply resolutions to multiple issues.

[/only]

The options available in the **Resolution** tab vary depending on the product and the specific type of issue identified.

[only XSIAM XDR]

* **View and run playbooks:** You can view and run recommended playbooks to help remediate an issue. In addition, you can see pending playbook tasks that require manual intervention. Click a task to open the workplan displaying the full playbook.

[/only]

[only CLOUD-PM CLOUD-RT]

* **View and run playbooks:** You can view and run recommended playbooks to help remediate an issue. In addition, you can see pending playbook tasks that require manual intervention. Click a task to open the workplan displaying the full playbook.
* **Execute manual tasks:** You can follow specific remediation instructions to resolve vulnerabilities, such as updating a package, applying a patch to a host, or running CLI commands.

[/only]

[only AGENTIX]

* **View and run playbooks:** You can view and run recommended playbooks to help remediate an issue. In addition, you can see pending playbook tasks that require manual intervention. Click a task to open the workplan displaying the full playbook.
* **Review agent actions:** When an issue triggers an automation rule, the rule runs an agent that performs actions using a built-in prompt. For these agent actions, you can view the entire conversation, which shows actions that are currently in progress, pending, or done.
* **Approve sensitive agent actions:** If an action is marked as sensitive, your approval is required before it proceeds. This ensures high-impact actions are executed only with direct human oversight.

[/only]
