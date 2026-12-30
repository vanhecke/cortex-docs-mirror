# xdm.source.user.key_management

Path: XSIAM Data Model Schema > XDM Fields > xdm.source > xdm.source.user > xdm.source.user.key_management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/source/user/key-management
Products: cortex-xsiam
The user who initiated the activity.

|  |  |
| --- | --- |
| Datatype | Compound.KeyManagement |
| Dataclass | Compound |

## Fields

#### `xdm.source.user.key_management.created_by`

|  |  |
| --- | --- |
| Description | The key management creator's name. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.source.user.key_management.last_modified`

|  |  |
| --- | --- |
| Description | Last modification time. |
| Datatype | UnixMillis |
| Dataclass | Scalar |

#### `xdm.source.user.key_management.last_modified_by`

|  |  |
| --- | --- |
| Description | The last identity to modify this key management. |
| Datatype | String |
| Dataclass | Scalar |
