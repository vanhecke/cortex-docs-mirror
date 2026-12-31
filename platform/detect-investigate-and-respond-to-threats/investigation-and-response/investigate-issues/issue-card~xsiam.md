# Issue card
> Use the issue card to investigate and respond to issues in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `issue-card.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-card, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/issue-card, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/issue-card, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/issue-card

[only XSIAM]

The Issue card provides a full breakdown of an issue, helping you understand the root cause and take action through relevant evidence, remediation guidance, and response options in Cortex XSIAM.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

The Issue card provides a full breakdown of an issue, helping you understand the root cause and take action through relevant evidence, remediation guidance, and response options.

[/only]

The issue card supports full case investigation by retaining case context. Once you have finished reviewing an issue, close the card to return to the initial case investigation.

Each issue card adapts to the type of issue you’re investigating, surfacing the most relevant information and tools at every stage of the workflow. While layouts may vary, most issues share a common set of tabs designed to support triage, investigation, and resolution.

### Overview

Displays a description of the issue and provides key information, including:

[only XSIAM XDR CLOUD-PM]

* Assignee
* Status
* Time at which the issue was created and updated
* Suggested automations to run on the issue. Click the automation to open to the Work Plan tab with details of the automation.
* Affected Assets with links to the affected asset cards
* Cases linked to the issue
* Detection rule that triggered the issue and any associated policies. Click to see more details or open the rule or policy directly.
*   Violated compliance standards and specific framework controls associated with the issue.

[/only]

[only XSIAM]

    **License Note:** Requires Cortex XSIAM Premium or the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-on.

[/only]

[only XDR]

    **License Note:** Requires the Cortex Cloud Posture Management or Cortex Cloud Runtime Security add-on.

[/only]

[only CLOUD-RT]

* Assignee
* Status
* Time at which the issue was created and updated
* Suggested automations to run on the issue. Click the automation to open the Work Plan tab with automation details.
* Affected Assets with links to the affected asset cards
* (For cloud issues and agent issues enriched with cloud context) The Unified Assets Inventory (UAI) asset ID for each involved asset found in the asset inventory, linking the issue to the asset it affects. For details, see [UAI asset ID in cloud and agent issues](../../../cases-and-issues/investigation-and-response/investigate-issues/uai-asset-id-in-cloud-and-agent-issues.md).
* Cases linked to the issue
* Detection rule that triggered the issue and any associated policies. Click to see more details or open the rule or policy directly.
*   Violated compliance standards and specific framework controls associated with the issue.

[/only]

    Click the expand icon to see a list of all standards associated with the issue and a granular breakdown of specific controls breached under each standard.
* If an automation rule triggered an automation (Quick Action, playbook, or agentic agent) to run on the issue, the name of the last automation to run on the issue is displayed.
* (For issues related to Container images) **Related Affected Assets** displays the assets that are related to the assets listed under **Affected Assets**. For example, if one of the associated assets is a container image running on a VM, the VM will be listed under this section.

The Evidence section contains information to help you investigate the issue, such as the causality chain.

[only CLOUD-RT]

For issues raised from cloud audit logs (AWS, Google Cloud, and Azure), the evidence section shows an attack graph, outstanding indicators, an attack timeline, and suggested XQL queries. For details, see [Investigate cloud audit log issues](../../../cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-audit-log-issues.md).

[/only]

**Note:**
**Note**

This section is context-specific and shows data according to the issue context.

### Resolution

[only XSIAM XDR CLOUD-PM]

Displays recommended remediation actions, and pending, in progress, and completed actions. For more information, see [Resolution actions](resolution-actions.md).

[/only]

[only CLOUD-RT]

Displays recommended remediation actions and pending, in progress, and completed actions. For more information, see [Resolution actions](resolution-actions.md).

[/only]

### Issue Information

Displays a summary of the issue, such as issue details , indicators, and outstanding tasks. Some fields are informational and some can be edited. Includes the following sections (depending on the layout):

* **Issue details**: A summary of the issue, such as type, severity, and when the issue occurred. You can update these fields as required.
* **Command and task results**: Lists any manual commands and playbook task results.
* **Work plan**: View or take action on the following:
  * **Playbook tasks**: When a playbook runs, any outstanding tasks appear. You can take various actions here or in the Work Plan tab.
  * **To-Do Tasks**: An ad-hoc item that is not attached to the Work Plan. Create tasks for users to complete as part of an investigation. These are like a To-Do list that you keep in an investigation on an ad-hoc basis, rather than the Work Plan, which follows a pre-defined process. You can view or create To-Do tasks.
* **Notes:** Helps you understand specific actions taken, and allows you to view conversations between analysts to see how they arrived at a certain decision. You can see the thought process behind identifying key evidence and identifying similar cases.
* **Malicious or suspicious indicators:** A list of any malicious or suspicious indicators. If you have the Threat Intel add-on, you can pivot to the Indicators page, where you can take further action on the indicator.
* **Indicator handling:** Take actions on indicators from the displayed options.

### Technical Information

Displays an overview of the information collected about the investigation, such as indicators, email information, URL screenshots, etc. When you run a playbook, the sections are automatically completed.

### Investigation Tools

Enables you to take action on the issue, such as converting a JSON file to CSV and checking if the IP address is in CIDR.

### War Room

A comprehensive collection of all investigation actions, artifacts, and collaboration. It is a chronological journal of the issue investigation. Each issue has a unique War Room. For information, see [Use the War Room in an investigation](use-the-war-room-in-an-investigation.md).

### Work Plan

A visual representation of the running playbook that is assigned to the issue. For more information, see [Use the Work Plan in an investigation](use-the-work-plan-in-an-investigation~xsiam.md).
