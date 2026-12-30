# xdm.target.user.idp

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.user > xdm.target.user.idp
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/user/idp
Products: cortex-xsiam
The target user.

|  |  |
| --- | --- |
| Datatype | Compound.Idp |
| Dataclass | Compound |

## Fields

#### `xdm.target.user.idp.provider`

|  |  |
| --- | --- |
| Description | The identity provider |
| Datatype | [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_PROVIDER_OKTA, XDM_CONST.IDENTITY_PROVIDER_AWS_IDENTITY_CENTER, XDM_CONST.IDENTITY_PROVIDER_AZURE_ACTIVE_DIRECTORY |
