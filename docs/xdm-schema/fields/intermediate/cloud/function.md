# xdm.intermediate.cloud.function

Path: XSIAM Data Model Schema > XDM Fields > xdm.intermediate > xdm.intermediate.cloud > xdm.intermediate.cloud.function
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/intermediate/cloud/function
Products: cortex-xsiam
Cloud function properties

|  |  |
| --- | --- |
| Datatype | Compound.Function |
| Dataclass | Compound |

## Fields

#### `xdm.intermediate.cloud.function.id`

|  |  |
| --- | --- |
| Description | A unique identifier of the function |
| Datatype | String |
| Dataclass | Scalar |
| Examples | arn:aws:lambda:us-east-2:496947949261:function:blank-python-demo-function-E7n1gkcfWTQ6 |

#### `xdm.intermediate.cloud.function.name`

|  |  |
| --- | --- |
| Description | Function name |
| Datatype | String |
| Dataclass | Scalar |
| Examples | blank-python-demo-function-E7n1gkcfWTQ6 |

#### `xdm.intermediate.cloud.function.version`

|  |  |
| --- | --- |
| Description | Function version |
| Datatype | String |
| Dataclass | Scalar |
| Examples | 42 |

#### `xdm.intermediate.cloud.function.request_id`

|  |  |
| --- | --- |
| Description | identifier of function invocation request |
| Datatype | String |
| Dataclass | Scalar |
| Examples | 543ebba1-9a63-4246-bbc8-f828bfc3c2e6 |

#### `xdm.intermediate.cloud.function.runtime`

|  |  |
| --- | --- |
| Description | function runtime provides a language-specific environment for the function to run |
| Datatype | String |
| Dataclass | Scalar |
| Examples | python3.8 |

#### `xdm.intermediate.cloud.function.arch`

|  |  |
| --- | --- |
| Description | The architecture {_of}. |
| Datatype | [`XDM_CONST.ARCH`](../../../consts/arch.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.ARCH_X86_64, XDM_CONST.ARCH_ARM64 |
