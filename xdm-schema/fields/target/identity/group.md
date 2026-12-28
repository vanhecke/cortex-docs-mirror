---
tags:
  - cortex-xsiam
---

# xdm.target.identity.group

The target identity.

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Group |
| Dataclass | Compound       |

## Fields

#### `xdm.target.identity.group.is_empty`

|             |                 |
| ----------- | --------------- |
| Description | Is group empty. |
| Datatype    | Boolean         |
| Dataclass   | Scalar          |

#### `xdm.target.identity.group.number_of_users`

|             |                         |
| ----------- | ----------------------- |
| Description | Amount of user members. |
| Datatype    | Number                  |
| Dataclass   | Scalar                  |

#### `xdm.target.identity.group.number_of_groups`

|             |                          |
| ----------- | ------------------------ |
| Description | Amount of group members. |
| Datatype    | Number                   |
| Dataclass   | Scalar                   |

#### `xdm.target.identity.group.is_nested`

|             |           |
| ----------- | --------- |
| Description | Is nested |
| Datatype    | Boolean   |
| Dataclass   | Scalar    |

#### `xdm.target.identity.group.dn`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The distinguished name of the target identity. |
| Datatype    | String                                         |
| Dataclass   | Scalar                                         |

#### `xdm.target.identity.group.domain_name`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The domain name of the target identity. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.target.identity.group.group_type`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The type of the group (e.g., security). |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.target.identity.group.guid`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The unique GUID of the target identity. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.target.identity.group.sid`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | The Security Identifier (SID) of the target identity. |
| Datatype    | String                                                |
| Dataclass   | Scalar                                                |

#### `xdm.target.identity.group.creation_time`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The creation time of the target identity |
| Datatype    | UnixMillis                               |
| Dataclass   | Scalar                                   |

#### `xdm.target.identity.group.last_modified_time`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The last modification time to the group. |
| Datatype    | UnixMillis                               |
| Dataclass   | Scalar                                   |

#### `xdm.target.identity.group.member_of`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | An array of the groups that this group is a member of. |
| Datatype    | String                                                 |
| Dataclass   | Array                                                  |
