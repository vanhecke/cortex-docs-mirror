# Groups commands

Path: Cortex Commands Guide > Groups commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/groups-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getSystemGroups](#getsystemgroups)

### getSystemGroups

***

Lists all user groups in the tenant with their metadata, including group UUIDs, names, roles, and tenant identifiers. Use this command to look up a group's UUID before assigning it to a case team with setCase.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| include_account_groups | Whether to include account-level groups (shared across tenants) in the results. Possible values are: true, false. Default is true. | Optional |

**Outputs**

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
