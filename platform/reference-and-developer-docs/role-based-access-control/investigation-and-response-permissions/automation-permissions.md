# Automation permissions
> Configure permissions for playbooks, scripts, playground, and automated exclusions in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions

This section covers permissions for playbooks, scripts, playground, and the Automated Exclusion Center.

[only XSIAM]

* [playbook-permissions](automation-permissions/playbook-permissions.md)
* [script-permissions](automation-permissions/script-permissions.md)
* [jobs-permissions](automation-permissions/jobs-permissions.md)
* [playground-permissions](automation-permissions/playground-permissions.md)
* [automation-exclusion-center-permissions](automation-permissions/automation-exclusion-center-permissions.md)

[/only]

**Warning:**
### Caution

Cortex enforces a strict permission dependency chain for automation and case management. You must grant at least View access to Scripts before you can grant access to Playbooks. Consequently, you must grant at least View access to Playbooks before you can enable Cases & Issues.
