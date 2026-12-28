---
tags:
  - cortex-xsiam
---

# xdm.source.identity.group

The identity who initiated the activity.

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Group |
| Dataclass | Compound       |

## Fields

#### `xdm.source.identity.group.is_empty`

|             |                 |
| ----------- | --------------- |
| Description | Is group empty. |
| Datatype    | Boolean         |
| Dataclass   | Scalar          |

#### `xdm.source.identity.group.number_of_users`

|             |                         |
| ----------- | ----------------------- |
| Description | Amount of user members. |
| Datatype    | Number                  |
| Dataclass   | Scalar                  |

#### `xdm.source.identity.group.number_of_groups`

|             |                          |
| ----------- | ------------------------ |
| Description | Amount of group members. |
| Datatype    | Number                   |
| Dataclass   | Scalar                   |

#### `xdm.source.identity.group.is_nested`

|             |           |
| ----------- | --------- |
| Description | Is nested |
| Datatype    | Boolean   |
| Dataclass   | Scalar    |

#### `xdm.source.identity.group.dn`

|             |                                                                    |
| ----------- | ------------------------------------------------------------------ |
| Description | The distinguished name of the identity who initiated the activity. |
| Datatype    | String                                                             |
| Dataclass   | Scalar                                                             |

#### `xdm.source.identity.group.domain_name`

|             |                                                             |
| ----------- | ----------------------------------------------------------- |
| Description | The domain name of the identity who initiated the activity. |
| Datatype    | String                                                      |
| Dataclass   | Scalar                                                      |

#### `xdm.source.identity.group.group_type`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The type of the group (e.g., security). |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.source.identity.group.guid`

|             |                                                             |
| ----------- | ----------------------------------------------------------- |
| Description | The unique GUID of the identity who initiated the activity. |
| Datatype    | String                                                      |
| Dataclass   | Scalar                                                      |

#### `xdm.source.identity.group.sid`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The Security Identifier (SID) of the identity who initiated the activity. |
| Datatype    | String                                                                    |
| Dataclass   | Scalar                                                                    |

#### `xdm.source.identity.group.creation_time`

|             |                                                              |
| ----------- | ------------------------------------------------------------ |
| Description | The creation time of the identity who initiated the activity |
| Datatype    | UnixMillis                                                   |
| Dataclass   | Scalar                                                       |

#### `xdm.source.identity.group.last_modified_time`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The last modification time to the group. |
| Datatype    | UnixMillis                               |
| Dataclass   | Scalar                                   |

#### `xdm.source.identity.group.member_of`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | An array of the groups that this group is a member of. |
| Datatype    | String                                                 |
| Dataclass   | Array                                                  |
