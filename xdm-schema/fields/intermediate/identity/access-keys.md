---
tags:
  - cortex-xsiam
---

# xdm.intermediate.identity.access\_keys

Access keys status and usage

|           |                    |
| --------- | ------------------ |
| Datatype  | Compound.AccessKey |
| Dataclass | Array              |

## Fields

#### `xdm.intermediate.identity.access_keys.id`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | The ID of the access key                                          |
| Datatype    | String                                                            |
| Dataclass   | Scalar                                                            |
| Examples    | AKIAIOSFODNN7EXAMPLE, e7c98b5e9b9f4d1d90c7b26a4bdf4c35c88f2d4b, 1 |

#### `xdm.intermediate.identity.access_keys.is_enabled`

|             |                               |
| ----------- | ----------------------------- |
| Description | The status of the access key. |
| Datatype    | Boolean                       |
| Dataclass   | Scalar                        |

#### `xdm.intermediate.identity.access_keys.expiration`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The expiration date for the access key, if applicable. |
| Datatype    | Timestamp                                              |
| Dataclass   | Scalar                                                 |

#### `xdm.intermediate.identity.access_keys.last_used`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The last date that the access key was used. |
| Datatype    | Timestamp                                   |
| Dataclass   | Scalar                                      |
