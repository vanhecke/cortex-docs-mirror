# xdm.target.user.policy.security_properties

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.user > xdm.target.user.policy > xdm.target.user.policy.security_properties
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/user/policy/security-properties
Products: cortex-xsiam
The target user.

|  |  |
| --- | --- |
| Datatype | Compound.SecurityProperties |
| Dataclass | Compound |

## Fields

#### `xdm.target.user.policy.security_properties.min_password_length`

|  |  |
| --- | --- |
| Description | The minimum password length policy. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.target.user.policy.security_properties.max_password_age`

|  |  |
| --- | --- |
| Description | The maximum age of a password (in days). |
| Datatype | Number |
| Dataclass | Scalar |
| Unit | Days |

#### `xdm.target.user.policy.security_properties.password_complexity_enabled`

|  |  |
| --- | --- |
| Description | Whether password complexity is enabled. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.target.user.policy.security_properties.lockout_threshold`

|  |  |
| --- | --- |
| Description | The number of failed sign-in attempts before an account is locked out. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.target.user.policy.security_properties.lockout_duration`

|  |  |
| --- | --- |
| Description | The duration for which an account is locked out. |
| Datatype | Number |
| Dataclass | Scalar |
| Unit | Minutes |
