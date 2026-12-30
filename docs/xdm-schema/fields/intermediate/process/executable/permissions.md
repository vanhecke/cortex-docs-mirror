# xdm.intermediate.process.executable.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.process > xdm.intermediate.process.executable > xdm.intermediate.process.executable.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/process/executable/permissions
Products: cortex-xsiam
The intermediate process.

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.intermediate.process.executable.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.intermediate.process.executable.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.intermediate.process.executable.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
