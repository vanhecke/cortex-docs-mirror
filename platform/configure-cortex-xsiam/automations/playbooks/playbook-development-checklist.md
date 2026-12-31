# Playbook development checklist
> Use this checklist to plan, build, test, and deploy Cortex playbooks.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../../configure-cortex-agentix/automations/playbooks/playbook-development-checklist.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/playbook-development-checklist, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/playbook-development-checklist, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/playbook-development-checklist, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/playbook-development-checklist

The playbook development checklist follows the logical flow for developing a playbook.

[only XDR CLOUD-RT]

[icon: playbook development flow 4]

[/only]

We recommend that you review the following steps to successfully implement your playbook.

[only XSIAM]

| Step | Details | See More |
|---|---|---|
| Step 1. Plan your playbook | During the initial planning stage when designing your use case, start defining the playbook flow.
Consider the process you want to automate and the steps and the decisions during the process. These steps and decisions become the playbook tasks.
| [Plan your playbook](plan-your-playbook.md) |
| Step 2. Build your playbook |

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Step | Details | See More |
|---|---|---|
| Step 1. Plan your playbook | During the initial planning stage when designing your use case, start defining the playbook flow.
Consider the process you want to automate and the steps and the decisions during the process. These steps and decisions become the playbook tasks.
| [See topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/plan-your-playbook.md) |
| Step 2. Build your playbook |

[/only]

- Use a playbook out-of-the-box, customize an existing playbook, or create a new playbook from scratch.

- Consider using the Automation Engineer agent to create, modify, and query playbooks (preview).

- The Agentic Playbook Builder preview feature is not enabled by default. To request access, contact [Cortex Product Management](mailto:dl-CortexAgentixDesignPartners@paloaltonetworks.com).

- Create playbook tasks, inputs, and outputs. Maintain playbook versioning to keep track of playbook development history.

[only XSIAM]

| [Build your playbook](build-your-playbook.md) |
| Step 3. Customize your playbook | Fine tune your playbook for your needs, including extracting indicators, extending context, and adding issue fields to the system. | [Customize your playbook](build-your-playbook/customize-your-playbook.md) |
| Step 4. Test your playbook | Debug errors in your playbook. Use playbook metadata to troubleshoot playbook performance. | [Test your playbook](build-your-playbook/test-your-playbook.md) |

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| [See topic](build-your-playbook.md) |
| Step 3. Customize your playbook | Fine tune your playbook for your needs, including extracting indicators, extending context, and adding issue fields to the system. | [See topic](build-your-playbook/customize-your-playbook.md) |
| Step 4. Test your playbook | Debug errors in your playbook. Use playbook metadata to troubleshoot playbook performance. | [See topic](../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/test-your-playbook.md) |

[/only]
