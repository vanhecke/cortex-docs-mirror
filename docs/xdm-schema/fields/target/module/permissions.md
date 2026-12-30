# xdm.target.module.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.module > xdm.target.module.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/module/permissions
Products: cortex-xsiam
The target module (loaded, unloaded, etc.).

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.target.module.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.module.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.module.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
