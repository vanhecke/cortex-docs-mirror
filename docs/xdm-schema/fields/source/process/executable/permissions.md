# xdm.source.process.executable.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.source > xdm.source.process > xdm.source.process.executable > xdm.source.process.executable.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/source/process/executable/permissions
Products: cortex-xsiam
The source process.

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.source.process.executable.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.source.process.executable.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.source.process.executable.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
