---
tags:
  - cortex-xsiam
---

# xdm.target.cloud.function

Cloud function properties

|           |                   |
| --------- | ----------------- |
| Datatype  | Compound.Function |
| Dataclass | Compound          |

## Fields

#### `xdm.target.cloud.function.id`

|             |                                                                                        |
| ----------- | -------------------------------------------------------------------------------------- |
| Description | A unique identifier of the function                                                    |
| Datatype    | String                                                                                 |
| Dataclass   | Scalar                                                                                 |
| Examples    | arn:aws:lambda:us-east-2:496947949261:function:blank-python-demo-function-E7n1gkcfWTQ6 |

#### `xdm.target.cloud.function.name`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | Function name                           |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |
| Examples    | blank-python-demo-function-E7n1gkcfWTQ6 |

#### `xdm.target.cloud.function.version`

|             |                  |
| ----------- | ---------------- |
| Description | Function version |
| Datatype    | String           |
| Dataclass   | Scalar           |
| Examples    | 42               |

#### `xdm.target.cloud.function.request_id`

|             |                                           |
| ----------- | ----------------------------------------- |
| Description | identifier of function invocation request |
| Datatype    | String                                    |
| Dataclass   | Scalar                                    |
| Examples    | 543ebba1-9a63-4246-bbc8-f828bfc3c2e6      |

#### `xdm.target.cloud.function.runtime`

|             |                                                                                   |
| ----------- | --------------------------------------------------------------------------------- |
| Description | function runtime provides a language-specific environment for the function to run |
| Datatype    | String                                                                            |
| Dataclass   | Scalar                                                                            |
| Examples    | python3.8                                                                         |

#### `xdm.target.cloud.function.arch`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The architecture {\_of}.                         |
| Datatype    | [`XDM_CONST.ARCH`](../../../consts/arch)         |
| Dataclass   | Scalar                                           |
| Examples    | XDM\_CONST.ARCH\_X86\_64, XDM\_CONST.ARCH\_ARM64 |
