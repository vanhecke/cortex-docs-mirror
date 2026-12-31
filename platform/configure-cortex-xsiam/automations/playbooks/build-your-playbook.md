# Build your playbook
> Build Cortex playbooks by configuring tasks, logic, and automation settings.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/build-your-playbook, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook

Depending on your use case, you can use or customize a system playbook or develop a new playbook from scratch.

Developing a new playbook from scratch enables a tailored solution for your use case, whereas customizing a system playbook can save time, reduce complexity, and be a more efficient way to meet your organization's specific security and issue response needs.

[only XSIAM]

**Warning:**
The ability to create, edit, or share custom playbooks is governed by access management. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**Note:**
### Important

[/only]

[only XDR CLOUD-RT AGENTIX]

The ability to create, edit, or share custom playbooks is governed by access management. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

[/only]

[only CLOUD-PM]

The ability to create, edit, or share custom playbooks is governed by access management. If certain options are unavailable, contact your administrator.

[/only]

Follow these steps to build a playbook.

| Task | Description | See More |
|---|---|---|
| Task 1. Choose from existing playbooks or create your own | Search for an out-of-the-box playbook to use, customize it, or create one based on your use case.
Use the AI-powered Agentic Playbook Builder (preview) to simplify playbook creation and management through an intuitive, interactive experience.

[only XSIAM]

### Note
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
| See [Choose from existing playbooks or create your own](build-your-playbook/choose-from-existing-playbooks-or-create-your-own.md). |
| Task 2. Configure playbook settings | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings. | See [Configure playbook settings](build-your-playbook/configure-playbook-settings.md). |
| Task 3. Add objects from the Task Library | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data. | See [Add objects from the Task Library](build-your-playbook/add-objects-from-the-task-library.md). |
| Task 4. Customize your playbook | Add scripts and sub-playbook loops, filtering and transforming data, extracting indicators, extending context, creating issue fields, polling, and more. | See [Customize your playbook](build-your-playbook/customize-your-playbook.md). |
| Task 5. Test your playbook | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger. | See [Test your playbook](build-your-playbook/test-your-playbook.md). |
| Task 6. Manage playbook content | Save versions of your playbook in Cortex XSIAM, or manage your playbook content development and testing using a remote repository. | See [Manage playbook content](build-your-playbook/manage-playbook-content.md). |

[/only]

[only XDR]

### Note
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
| See [topic](build-your-playbook/choose-from-existing-playbooks-or-create-your-own.md). |
| Task 2. Configure playbook settings | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings. | See [topic](build-your-playbook/configure-playbook-settings.md). |
| Task 3. Add objects from the Task Library | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data. | See [topic](build-your-playbook/add-objects-from-the-task-library.md). |
| Task 4. Customize your playbook | Add scripts and sub-playbook loops, filter and transform data, extract indicators, extend context, create issue fields, poll, and more. | See [topic](build-your-playbook/customize-your-playbook.md). |
| Task 5. Test your playbook | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger. | See [topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook.md). |
| Task 6. Manage playbook content | Save versions of your playbook in Cortex XDR. | See [topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/manage-playbook-content.md). |

[/only]

[only CLOUD-PM]

### Note
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
| [See topic](build-your-playbook/configure-playbook-settings.md). |
| Task 2. Configure playbook settings | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings. | [See topic](build-your-playbook/configure-playbook-settings.md). |
| Task 3. Add objects from the Task Library | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data. | [See topic](playbooks-overview.md). |
| Task 4. Customize your playbook | Customize your playbook, including adding scripts and sub-playbook loops, filtering and transforming data, extracting indicators, extending context, creating issue fields, and polling. | [See topic](build-your-playbook/customize-your-playbook.md). |
| Task 5. Test your playbook | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger. | [See topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook.md). |
| Task 6. Manage playbook content | Save versions of your playbook. | See topic. |

**Add a group**

1. Click **+ Add Input Group** or **+ Add Output Group**.
2. Enter a group name and description and click the check mark.
3. Add fields to the group.

**Note:**
If you do not add any fields, the group will be deleted when you click **Save**.

[/only]

[only CLOUD-RT]

### Note
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
| See [Choose from existing playbooks or create your own](build-your-playbook/choose-from-existing-playbooks-or-create-your-own.md). |
| Task 2. Configure playbook settings | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings. | See [Configure playbook settings](build-your-playbook/configure-playbook-settings.md). |
| Task 3. Add objects from the Task Library | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data. | See [Add objects from the Task Library](build-your-playbook/add-objects-from-the-task-library.md). |
| Task 4. Customize your playbook | Add scripts and sub-playbook loops, filter and transform data, extract indicators, extend context, create issue fields, poll, and more. | See [Customize your playbook](build-your-playbook/customize-your-playbook.md). |
| Task 5. Test your playbook | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger. | See [Test your playbook](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook.md). |
| Task 6. Manage playbook content | Save versions of your playbook. | See [Manage playbook content](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/manage-playbook-content.md). |

[/only]

[only AGENTIX]

### Note
The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).
| [See topic](build-your-playbook/choose-from-existing-playbooks-or-create-your-own.md). |
| Task 2. Configure playbook settings | Define playbook settings, such as playbook triggers, inputs and outputs, and general settings. | [See topic](build-your-playbook/configure-playbook-settings.md). |
| Task 3. Add objects from the Task Library | The **Task Library** contains AI prompts, scripts, sub-playbooks, and tasks that enable you to communicate with end users, set conditions, and store relevant data. | [See topic](build-your-playbook/add-objects-from-the-task-library.md). |
| Task 4. Customize your playbook | Customize your playbook, including adding scripts and sub-playbook loops, filtering and transforming data, extracting indicators, extending context, creating issue fields, and polling. | [See topic](build-your-playbook/customize-your-playbook.md). |
| Task 5. Test your playbook | Set breakpoints, conditional breakpoints, skip tasks, and input and output overrides in the playbook debugger. | [See topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook.md). |
| Task 6. Manage playbook content | Save versions of your playbook in Cortex XSIAM, or manage your playbook content development and testing using a remote repository. | [See topic](build-your-playbook/manage-playbook-content.md). |

[/only]
