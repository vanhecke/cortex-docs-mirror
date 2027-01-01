# xdm.target.user.group
Applies to: XSIAM
src: xsiam-data-model-schema/fields/target/user/group

The target user.

Datatype: Compound.Group
Dataclass: Compound

## Fields

#### `xdm.target.user.group.is_empty`

Description: Is group empty.
Datatype: Boolean
Dataclass: Scalar

#### `xdm.target.user.group.number_of_users`

[shared B0066]

#### `xdm.target.user.group.number_of_groups`

[shared B0067]

#### `xdm.target.user.group.is_nested`

Description: Is nested
Datatype: Boolean
Dataclass: Scalar

#### `xdm.target.user.group.dn`

Description: The distinguished name of the target user.
Datatype: String
Dataclass: Scalar

#### `xdm.target.user.group.domain_name`

Description: The domain name of the target user.
Datatype: String
Dataclass: Scalar

#### `xdm.target.user.group.group_type`

Description: The type of the group (e.g., security).
Datatype: String
Dataclass: Scalar

#### `xdm.target.user.group.guid`

Description: The unique GUID of the target user.
Datatype: String
Dataclass: Scalar

#### `xdm.target.user.group.sid`

Description: The Security Identifier (SID) of the target user.
Datatype: String
Dataclass: Scalar

#### `xdm.target.user.group.creation_time`

Description: The creation time of the target user
Datatype: UnixMillis
Dataclass: Scalar

#### `xdm.target.user.group.last_modified_time`

Description: The last modification time to the group.
Datatype: UnixMillis
Dataclass: Scalar

#### `xdm.target.user.group.member_of`

Description: An array of the groups that this group is a member of.
Datatype: String
Dataclass: Array
