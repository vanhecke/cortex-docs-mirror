# Groups commands
Applies to: XSIAM XDR CLOUD CLOUD-RT CLOUD-PM AGENTIX
src: cortex-commands-guide/cortex-commands-guide/groups-commands

* getSystemGroups

### getSystemGroups

Lists all user groups in the tenant with their metadata, including group UUIDs, names, roles, and tenant identifiers. Use this command to look up a group's UUID before assigning it to a case team with setCase.

**Required licenses**

[shared B0064]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| include\_account\_groups | Whether to include account-level groups (shared across tenants) in the results. Possible values are: true, false. Default is true. | Optional |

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
