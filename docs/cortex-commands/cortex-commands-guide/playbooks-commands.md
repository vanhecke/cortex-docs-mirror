# Playbooks commands

Path: Cortex Commands Guide > Playbooks commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/playbooks-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [runPlaybook](#runplaybook)

### runPlaybook

***

Runs an automation playbook on the specified issues, executing its configured tasks against each issue. The playbook argument accepts either a playbook name or a playbook ID.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| playbook | The playbook name or ID to execute. | Required |
| issue_ids | A comma-separated list of issue IDs on which to execute the playbook. | Required |

There are no outputs for this command.
