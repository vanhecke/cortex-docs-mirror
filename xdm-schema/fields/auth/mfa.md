---
tags:
  - cortex-xsiam
---

# xdm.auth.mfa

Details about the multi-factor authentication attempt.

|           |              |
| --------- | ------------ |
| Datatype  | Compound.Mfa |
| Dataclass | Compound     |

## Fields

#### `xdm.auth.mfa.method`

|             |                                                                    |
| ----------- | ------------------------------------------------------------------ |
| Description | The method being used by the multi-factor authentication provider. |
| Datatype    | String                                                             |
| Dataclass   | Scalar                                                             |

#### `xdm.auth.mfa.provider`

|             |                                           |
| ----------- | ----------------------------------------- |
| Description | The multi-factor authentication provider. |
| Datatype    | String                                    |
| Dataclass   | Scalar                                    |

#### `xdm.auth.mfa.client_details`

|             |                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| Description | Additional information about the client, as reported by the the multi-factor authentication provider. |
| Datatype    | String                                                                                                |
| Dataclass   | Scalar                                                                                                |
