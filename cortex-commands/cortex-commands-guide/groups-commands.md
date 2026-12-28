---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Groups commands

* [getSystemGroups](#getsystemgroups)

### getSystemGroups

***

Lists all user groups in the tenant with their metadata, including group UUIDs, names, roles, and tenant identifiers. Use this command to look up a group's UUID before assigning it to a case team with setCase.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name            | Description                                                                                                                        | Required |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | -------- |
| include\_account\_groups | Whether to include account-level groups (shared across tenants) in the results. Possible values are: true, false. Default is true. | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.SystemGroup.groupId** _string_

Unique group identifier (UUID with tenant suffix).

**Core.SystemGroup.groupName** _string_

Display name of the group.

**Core.SystemGroup.roleName** _string_

Role assigned to this group. May be empty when no role is set.

**Core.SystemGroup.groupType** _string_

Group type. 'Custom' for tenant-defined groups, 'AD' for Active Directory groups.

**Core.SystemGroup.xdrId** _string_

Tenant XDR ID. The value '0' indicates an account-level (cross-tenant) group.

</details>
