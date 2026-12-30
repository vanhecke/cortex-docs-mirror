# xdm.target.identity.idp

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.identity > xdm.target.identity.idp
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/identity/idp
Products: cortex-xsiam
The target identity.

|  |  |
| --- | --- |
| Datatype | Compound.Idp |
| Dataclass | Compound |

## Fields

#### `xdm.target.identity.idp.provider`

|  |  |
| --- | --- |
| Description | The identity provider |
| Datatype | [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.IDENTITY_PROVIDER_OKTA, XDM_CONST.IDENTITY_PROVIDER_AWS_IDENTITY_CENTER, XDM_CONST.IDENTITY_PROVIDER_AZURE_ACTIVE_DIRECTORY |
