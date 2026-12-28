---
description: >-
  Explore Cortex AgentiX playbook capabilities, including visual workflows,
  custom code, approvals, loops, AI tasks, and execution tracking.
tags:
  - cortex-agentix
---

# Playbook capabilities

Playbooks automate response workflows. Build them in a visual drag-and-drop editor, and add custom code where you need it.

### Build playbooks

* **Visual editor:** Drag tasks from the task library and connect them. No code is required for most workflows.
* **Custom code:** Write scripts in Python, PowerShell, or JavaScript, and call them from tasks.
* **Prebuilt content:** Install playbooks and integrations from the Marketplace, including common response playbooks for phishing, malware, and identity compromise, then customize them.

### Task types and flow control

| Capability            | How                                                                                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Conditional branching | **Conditional** tasks branch on built-in conditions, script results, or a manual decision.                                                            |
| Approval gates        | An **Ask** conditional task or a **Data Collection** task pauses the playbook until a user responds, for example by email, Slack, or Microsoft Teams. |
| Loops                 | Configure a loop on a **sub-playbook** task: built-in conditions, **For each input**, or a loop automation. The default maximum is 100 iterations.    |
| Reuse                 | Call **sub-playbooks** from parent playbooks to build reusable blocks.                                                                                |
| AI steps              | **AI Prompt** tasks reason over playbook data and return text. Follow those tasks with a parsing script or conditional task                           |

See [Configure a sub-playbook loop](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/customize-your-playbook/configure-a-sub-playbook-loop) and [Add sub-playbooks](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks).

### Error handling

Script-based tasks support retries (count and interval) and an error-handling action: **Stop**, **Continue**, or **Continue on error path**. Use an error path to run cleanup steps, notify an analyst, or open a ticket. See [Configure script error handling in a playbook](https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/configure-script-error-handling-in-a-playbook).

### Track execution

The **Work Plan** shows each task's status, inputs, and outputs in real time. The War Room records commands and playbook tasks for each issue.

{% hint style="info" %}
How long it takes to build and test a playbook depends mostly on its integrations and approvals: API credentials, permissions, and organizational sign-off. Start from a Marketplace playbook and test it in the playground.
{% endhint %}
