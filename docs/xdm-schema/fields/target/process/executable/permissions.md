# xdm.target.process.executable.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.process > xdm.target.process.executable > xdm.target.process.executable.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/process/executable/permissions
Products: cortex-xsiam
The target process.

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.target.process.executable.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.process.executable.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.process.executable.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
