---
tags:
  - cortex-xsiam
---

# xdm.source.user.key\_management

The user who initiated the activity.

|           |                        |
| --------- | ---------------------- |
| Datatype  | Compound.KeyManagement |
| Dataclass | Compound               |

## Fields

#### `xdm.source.user.key_management.created_by`

|             |                                    |
| ----------- | ---------------------------------- |
| Description | The key management creator's name. |
| Datatype    | String                             |
| Dataclass   | Scalar                             |

#### `xdm.source.user.key_management.last_modified`

|             |                         |
| ----------- | ----------------------- |
| Description | Last modification time. |
| Datatype    | UnixMillis              |
| Dataclass   | Scalar                  |

#### `xdm.source.user.key_management.last_modified_by`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The last identity to modify this key management. |
| Datatype    | String                                           |
| Dataclass   | Scalar                                           |
