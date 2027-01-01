# xdm.intermediate.identity.group
Applies to: XSIAM
src: xsiam-data-model-schema/fields/intermediate/identity/group

The intermediate identity.

Datatype: Compound.Group
Dataclass: Compound

## Fields

#### `xdm.intermediate.identity.group.is_empty`

Description: Is group empty.
Datatype: Boolean
Dataclass: Scalar

#### `xdm.intermediate.identity.group.number_of_users`

[shared B0066]

#### `xdm.intermediate.identity.group.number_of_groups`

[shared B0067]

#### `xdm.intermediate.identity.group.is_nested`

Description: Is nested
Datatype: Boolean
Dataclass: Scalar

#### `xdm.intermediate.identity.group.dn`

Description: The distinguished name of the intermediate identity.
Datatype: String
Dataclass: Scalar

#### `xdm.intermediate.identity.group.domain_name`

Description: The domain name of the intermediate identity.
Datatype: String
Dataclass: Scalar

#### `xdm.intermediate.identity.group.group_type`

Description: The type of the group (e.g., security).
Datatype: String
Dataclass: Scalar

#### `xdm.intermediate.identity.group.guid`

Description: The unique GUID of the intermediate identity.
Datatype: String
Dataclass: Scalar

#### `xdm.intermediate.identity.group.sid`

Description: The Security Identifier (SID) of the intermediate identity.
Datatype: String
Dataclass: Scalar

#### `xdm.intermediate.identity.group.creation_time`

Description: The creation time of the intermediate identity
Datatype: UnixMillis
Dataclass: Scalar

#### `xdm.intermediate.identity.group.last_modified_time`

Description: The last modification time to the group.
Datatype: UnixMillis
Dataclass: Scalar

#### `xdm.intermediate.identity.group.member_of`

Description: An array of the groups that this group is a member of.
Datatype: String
Dataclass: Array
