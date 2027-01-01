# Playbooks commands
Applies to: XSIAM XDR CLOUD CLOUD-RT CLOUD-PM AGENTIX
src: cortex-commands-guide/cortex-commands-guide/playbooks-commands

* runPlaybook

### runPlaybook

Runs an automation playbook on the specified issues, executing its configured tasks against each issue. The playbook argument accepts either a playbook name or a playbook ID.

**Required licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| playbook | The playbook name or ID to execute. | Required |
| issue\_ids | A comma-separated list of issue IDs on which to execute the playbook. | Required |

There are no outputs for this command.
