---
tags:
  - cortex-xsiam
---

# xdm.intermediate.user.group

The intermediate user.

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Group |
| Dataclass | Compound       |

## Fields

#### `xdm.intermediate.user.group.is_empty`

|             |                 |
| ----------- | --------------- |
| Description | Is group empty. |
| Datatype    | Boolean         |
| Dataclass   | Scalar          |

#### `xdm.intermediate.user.group.number_of_users`

|             |                         |
| ----------- | ----------------------- |
| Description | Amount of user members. |
| Datatype    | Number                  |
| Dataclass   | Scalar                  |

#### `xdm.intermediate.user.group.number_of_groups`

|             |                          |
| ----------- | ------------------------ |
| Description | Amount of group members. |
| Datatype    | Number                   |
| Dataclass   | Scalar                   |

#### `xdm.intermediate.user.group.is_nested`

|             |           |
| ----------- | --------- |
| Description | Is nested |
| Datatype    | Boolean   |
| Dataclass   | Scalar    |

#### `xdm.intermediate.user.group.dn`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The distinguished name of the intermediate user. |
| Datatype    | String                                           |
| Dataclass   | Scalar                                           |

#### `xdm.intermediate.user.group.domain_name`

|             |                                           |
| ----------- | ----------------------------------------- |
| Description | The domain name of the intermediate user. |
| Datatype    | String                                    |
| Dataclass   | Scalar                                    |

#### `xdm.intermediate.user.group.group_type`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The type of the group (e.g., security). |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.intermediate.user.group.guid`

|             |                                           |
| ----------- | ----------------------------------------- |
| Description | The unique GUID of the intermediate user. |
| Datatype    | String                                    |
| Dataclass   | Scalar                                    |

#### `xdm.intermediate.user.group.sid`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The Security Identifier (SID) of the intermediate user. |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.intermediate.user.group.creation_time`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | The creation time of the intermediate user |
| Datatype    | UnixMillis                                 |
| Dataclass   | Scalar                                     |

#### `xdm.intermediate.user.group.last_modified_time`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The last modification time to the group. |
| Datatype    | UnixMillis                               |
| Dataclass   | Scalar                                   |

#### `xdm.intermediate.user.group.member_of`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | An array of the groups that this group is a member of. |
| Datatype    | String                                                 |
| Dataclass   | Array                                                  |
