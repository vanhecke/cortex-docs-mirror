# xdm.intermediate.user.app_registration.owners

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.user > xdm.intermediate.user.app_registration > xdm.intermediate.user.app_registration.owners
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/user/app-registration/owners
Products: cortex-xsiam
List of Azure Entra ID users who are owners of this app registration.

|  |  |
| --- | --- |
| Datatype | Compound.AppRegistrationOwner |
| Dataclass | Array |

## Fields

#### `xdm.intermediate.user.app_registration.owners.id`

|  |  |
| --- | --- |
| Description | The id of Azure Entra ID owner. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | 92a41fdb-580a-4502-8fca-123456ggft44, 958gg84y-580a-4502-8fca-123456ggft44 |

#### `xdm.intermediate.user.app_registration.owners.userPrincipalName`

|  |  |
| --- | --- |
| Description | The User Principal Name of Azure Entra ID owner. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | jon.doe@mycompany.com, jan.darc@mybettercompany.com |
