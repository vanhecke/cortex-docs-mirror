# xdm.email.attachment.permissions

Path: XSIAM Data Model Schema > XDM Fields > xdm.email > xdm.email.attachment > xdm.email.attachment.permissions
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/email/attachment/permissions
Products: cortex-xsiam
the email attachment

|  |  |
| --- | --- |
| Datatype | Compound.Permissions |
| Dataclass | Compound |

## Fields

#### `xdm.email.attachment.permissions.owner`

|  |  |
| --- | --- |
| Description | The user permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.email.attachment.permissions.group`

|  |  |
| --- | --- |
| Description | The group permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |

#### `xdm.email.attachment.permissions.others`

|  |  |
| --- | --- |
| Description | The other permissions of the the file. |
| Datatype | String |
| Dataclass | Array |
| Examples | \['r', 'w', 'x'] |
