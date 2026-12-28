---
tags:
  - cortex-xsiam
---

# xdm.target.process.executable.permissions

The target process.

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.Permissions |
| Dataclass | Compound             |

## Fields

#### `xdm.target.process.executable.permissions.owner`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The user permissions of the the file. |
| Datatype    | String                                |
| Dataclass   | Array                                 |
| Examples    | \['r', 'w', 'x']                      |

#### `xdm.target.process.executable.permissions.group`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The group permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |

#### `xdm.target.process.executable.permissions.others`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The other permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |
