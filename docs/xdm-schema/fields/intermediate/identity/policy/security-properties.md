# xdm.intermediate.identity.policy.security_properties

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.identity > xdm.intermediate.identity.policy > xdm.intermediate.identity.policy.security_properties
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/identity/policy/security-properties
Products: cortex-xsiam
The intermediate identity.

|  |  |
| --- | --- |
| Datatype | Compound.SecurityProperties |
| Dataclass | Compound |

## Fields

#### `xdm.intermediate.identity.policy.security_properties.min_password_length`

|  |  |
| --- | --- |
| Description | The minimum password length policy. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.intermediate.identity.policy.security_properties.max_password_age`

|  |  |
| --- | --- |
| Description | The maximum age of a password (in days). |
| Datatype | Number |
| Dataclass | Scalar |
| Unit | Days |

#### `xdm.intermediate.identity.policy.security_properties.password_complexity_enabled`

|  |  |
| --- | --- |
| Description | Whether password complexity is enabled. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.intermediate.identity.policy.security_properties.lockout_threshold`

|  |  |
| --- | --- |
| Description | The number of failed sign-in attempts before an account is locked out. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.intermediate.identity.policy.security_properties.lockout_duration`

|  |  |
| --- | --- |
| Description | The duration for which an account is locked out. |
| Datatype | Number |
| Dataclass | Scalar |
| Unit | Minutes |
