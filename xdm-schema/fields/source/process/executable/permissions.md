---
tags:
  - cortex-xsiam
---

# xdm.source.process.executable.permissions

The source process.

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.Permissions |
| Dataclass | Compound             |

## Fields

#### `xdm.source.process.executable.permissions.owner`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The user permissions of the the file. |
| Datatype    | String                                |
| Dataclass   | Array                                 |
| Examples    | \['r', 'w', 'x']                      |

#### `xdm.source.process.executable.permissions.group`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The group permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |

#### `xdm.source.process.executable.permissions.others`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The other permissions of the the file. |
| Datatype    | String                                 |
| Dataclass   | Array                                  |
| Examples    | \['r', 'w', 'x']                       |
