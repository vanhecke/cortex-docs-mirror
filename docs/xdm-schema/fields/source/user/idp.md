# xdm.source.user.idp

Path: XSIAM Data Model Schema > XDM Fields > xdm.source > xdm.source.user > xdm.source.user.idp
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/source/user/idp
Products: cortex-xsiam
The user who initiated the activity.

|  |  |
| --- | --- |
| Datatype | Compound.Idp |
| Dataclass | Compound |

## Fields

#### `xdm.source.user.idp.provider`

|  |  |
| --- | --- |
| Description | The identity provider |
| Datatype | [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_PROVIDER_OKTA, XDM_CONST.IDENTITY_PROVIDER_AWS_IDENTITY_CENTER, XDM_CONST.IDENTITY_PROVIDER_AZURE_ACTIVE_DIRECTORY |
