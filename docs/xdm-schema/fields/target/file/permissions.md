# xdm.target.file.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.file > xdm.target.file.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/file/permissions
Products: cortex-xsiam
The file that has been created, modified, or deleted.

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.target.file.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.file.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.target.file.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
