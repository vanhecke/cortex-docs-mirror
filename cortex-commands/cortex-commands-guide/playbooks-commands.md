---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Playbooks commands

* [runPlaybook](#runplaybook)

### runPlaybook

***

Runs an automation playbook on the specified issues, executing its configured tasks against each issue. The playbook argument accepts either a playbook name or a playbook ID.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                           | Required |
| ------------- | --------------------------------------------------------------------- | -------- |
| playbook      | The playbook name or ID to execute.                                   | Required |
| issue\_ids    | A comma-separated list of issue IDs on which to execute the playbook. | Required |

</details>

There are no outputs for this command.
