---
tags:
  - cortex-xsiam
---

# xdm.email.attachment.permissions

the email attachment

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.Permissions |
| Dataclass | Compound             |

## Fields

#### `xdm.email.attachment.permissions.owner`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The user permissions of the the file. |
| Datatype    | String                                |
| Dataclass   | Array                                 |
| Examples    | \['r', 'w', 'x']                      |

#### `xdm.email.attachment.permissions.group`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The group permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |

#### `xdm.email.attachment.permissions.others`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The other permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |
