---
description: >-
  Use the private preview Agentic Playbook Builder in Cortex XSIAM to create,
  optimize, and troubleshoot playbooks using natural language and security best
  practices.
---

# Accelerate playbook development using the Agentic Playbook Builder (private preview)

The Agentic Playbook Builder leverages the Automation Engineer agent to enable security teams to create, optimize, and troubleshoot playbooks using natural language and security best practices.

{% hint style="info" %}
### Note

During the private preview phase, consumed Compute Units for the Agentic Playbook Builder are free, they will not be charged against your license usage.
{% endhint %}

### Agentic Playbook Builder capabilities in Cortex XSIAM

* **Creating new playbooks**\
  Generate functional, structured playbooks from a natural language prompt. The builder automatically matches optimal marketplace integrations, embeds security best practices, and optimizes performance.\
  Example:\
  “Create a playbook that is triggered by a new network alert containing an IP address. First, run standard IP enrichment and threat intelligence lookups to triage the IP and check for associated malware. Next, add a conditional task to evaluate if the IP is marked as malicious. If it is malicious, send an email to IT@palo.com. If benign, close the incident.”
* **Maintaining and optimizing existing playbooks**\
  Modify existing tasks, logic, triggers, or integrations using conversational follow-ups. The builder scans available automations, optimizes workflow execution, and highlights potential bugs or design flaws.\
  Example:
  * “Add error handling to this flow”
  * “In the 'Is Malicious' condition, change the target email address to security-ops@palo.com.”
* **Learning and extracting information (querying and explaining)**\
  Ask the agent questions to understand complex workflow logic, break down custom scripts, or troubleshoot specific tasks. You can query and extract details from existing or out-of-the-box system playbooks.\
  Example:
  * "Explain the logic behind the conditional branch in this playbook."
  * "How do I use the AgentiX SDK to add a custom header to the outgoing email task in this workflow?"

{% hint style="info" %}
### Note

The Automation Engineer agent is available with the Cortex Agentic Assistant, for users with playbook view/edit permissions and Interact with agent enabled.

For more information, see [Agentic Assistant role-based access control](../../configure-the-cortex-agentic-assistant-1/agentic-assistant-role-based-access-control).
{% endhint %}

### Use the Agentic Playbook Builder in Cortex XSIAM

1. Navigate to **Investigation & Response** → **Automation** → **Playbooks**.
2. Create a new playbook or open an existing one to enter the Playbook Editor.
3. Click the **Agentic Assistant** icon. The **Agentic Assistant** pane opens with the Automation Engineer agent automatically selected.
4. In the chat interface, enter a natural language prompt describing the automation you want to build or the change you want to make.\
   The agent automatically uses the active playbook as context. Any request to create, modify, or query details applies specifically to that playbook.\
   Example:
   * "Build a playbook that is triggered by a phishing alert, extracts the sender's domain, and checks its reputation using VirusTotal. If malicious, block the domain in Okta and notify the security team via Slack."
   * “Create a playbook that is triggered by a new network alert containing an IP address. First, run standard IP enrichment and threat intelligence lookups to triage the IP and check for associated malware. Next, add a conditional task to evaluate if the IP is marked as malicious. If it is malicious, use the mail integration to send an email to IT@palo.com containing the IP address, the alert details, and the associated malware context. If it is benign, close the incident.”
5. Click the submit arrow or press **Enter** to submit the prompt.\
   The Agentic Assistant then displays:
   * The plan describing the steps taken, including retrieving relevant integrations and generating playbook logic.
   * A playbook preview card showing playbook metadata, task counts, revision numbers, and visual expansion options.
6. Refine the logic interactively by providing additional conversational instructions.\
   You can for example provide additional instructions such as "Add a 10-minute delay before the Slack notification".\
   If the agent cannot find a specific command or script for a task, it creates a placeholder task in the editor for you to complete manually.
7. Click **Use this revision** to push the AI-generated logic to the Playbook Editor.\
   Revisions can only be applied while in Edit Mode. If you have unsaved manual changes, the system prompts you to confirm before overwriting them.

### Track AI-assisted Cortex XSIAM playbook development

To help maintain visibility into which automations were created or modified by AI:

* Any playbook generated or significantly modified by the agent is automatically assigned the **AI Assisted** tag.
* The Agentic Assistant maintains a history of your conversation and revisions, allowing you to compare versions or revert to an earlier state.

### Agentic Playbook Builder best practices

You do not need a perfect prompt on the first try. Use iterative feedback to fine-tune your playbook.

Example:

* "Add error handling for the VirusTotal task."
* "Change the notification channel from Slack to Microsoft Teams."
* "Ensure the playbook only triggers if the severity is High."

### Known limitations

During the private preview phase, keep the following temporary performance guidelines and feature constraints in mind to ensure an effective evaluation of the Agentic Playbook Builder.

* Playbook generation and edit speeds\
  Generating or modifying playbooks takes approximately 3 minutes for small playbooks, 5 minutes for medium playbooks, and 8 minutes for large playbooks.
* Marketplace scope\
  The agent currently accesses installed platform content only. Full access to Marketplace will be introduced at General Availability (GA).
* Interactive clarification\
  Guided workflows to help refine incomplete prompts will be added at GA.
* SOP / SOW file ingestion\
  Direct file upload for Statements of Work (SOW) and automation guidelines will be available at GA.
* Compute Unit metrics\
  Usage tracking metrics for Compute Units are currently unavailable and will roll out in upcoming releases.
* Knowledge customization\
  Adding custom files links to agents is not available for the private preview phase.

<br>
