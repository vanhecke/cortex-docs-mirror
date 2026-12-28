---
description: Build a playbook by adding tasks, inputs, and logic.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Build your playbook

Depending on your use case, you can use or customize a system playbook or develop a new playbook from scratch.

Developing a new playbook from scratch enables a tailored solution for your use case, whereas customizing a system playbook can save time, reduce complexity, and be a more efficient way to meet your organization's specific security and issue response needs.

{% hint style="info" %}
### Important

The ability to create, edit, or share custom playbooks is governed by access management. If certain options are unavailable, contact your administrator.
{% endhint %}

Follow these steps to build a playbook.

| Task                                                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | See More                                                      |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Task 1. Choose from existing playbooks or create your own | <p>Search for an out-of-the-box playbook to use, customize it, or create one based on your use case.<br>Use the AI-powered Agentic Playbook Builder (preview) to simplify playbook creation and management through an intuitive, interactive experience.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact <a href="mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com">Cortex Product Management</a>.</p></div> | [See topic](build-your-playbook/configure-playbook-settings). |
| Task 2. Configure playbook settings                       | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | [See topic](build-your-playbook/configure-playbook-settings). |
| Task 3. Add objects from the Task Library                 | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data.                                                                                                                                                                                                                                                                                                                                                                                                             | [See topic](playbooks-overview).                              |
| Task 4. Customize your playbook                           | Customize your playbook, including adding scripts and sub-playbook loops, filtering and transforming data, extracting indicators, extending context, creating issue fields, and polling.                                                                                                                                                                                                                                                                                                                                                                                        | [See topic](build-your-playbook/customize-your-playbook).     |
| Task 5. Test your playbook                                | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | [See topic](build-your-playbook/test-your-playbook).          |
| Task 6. Manage playbook content                           | Save versions of your playbook.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | See topic.                                                    |

<details>

<summary>Add a group</summary>

1. Click **+ Add Input Group** or **+ Add Output Group**.
2. Enter a group name and description and click the check mark.
3. Add fields to the group.

{% hint style="info" %}
### Note

If you do not add any fields, the group will be deleted when you click **Save**.
{% endhint %}

</details>
