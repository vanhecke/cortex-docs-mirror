# xdm.source.identity.idp

Path: XSIAM Data Model Schema > XDM Fields > xdm.source > xdm.source.identity > xdm.source.identity.idp
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/source/identity/idp
Products: cortex-xsiam
The identity who initiated the activity.

|  |  |
| --- | --- |
| Datatype | Compound.Idp |
| Dataclass | Compound |

## Fields

#### `xdm.source.identity.idp.provider`

|  |  |
| --- | --- |
| Description | The identity provider |
| Datatype | [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_PROVIDER_OKTA, XDM_CONST.IDENTITY_PROVIDER_AWS_IDENTITY_CENTER, XDM_CONST.IDENTITY_PROVIDER_AZURE_ACTIVE_DIRECTORY |
