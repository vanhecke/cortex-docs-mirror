# xdm.auth.mfa

Path: XSIAM Data Model Schema > XDM Fields > xdm.auth > xdm.auth.mfa
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/auth/mfa
Products: cortex-xsiam
Details about the multi-factor authentication attempt.

|  |  |
| --- | --- |
| Datatype | Compound.Mfa |
| Dataclass | Compound |

## Fields

#### `xdm.auth.mfa.method`

|  |  |
| --- | --- |
| Description | The method being used by the multi-factor authentication provider. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.auth.mfa.provider`

|  |  |
| --- | --- |
| Description | The multi-factor authentication provider. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.auth.mfa.client_details`

|  |  |
| --- | --- |
| Description | Additional information about the client, as reported by the the multi-factor authentication provider. |
| Datatype | String |
| Dataclass | Scalar |
