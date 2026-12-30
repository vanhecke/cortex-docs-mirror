# xdm.target.file_before.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.file_before > xdm.target.file_before.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/file-before/permissions
Products: cortex-xsiam
The file before the action.

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.target.file_before.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.file_before.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.file_before.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
