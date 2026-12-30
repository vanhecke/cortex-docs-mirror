# xdm.target.registry_before

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.registry_before
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/registry-before
Products: cortex-xsiam
before the action.

|  |  |
| --- | --- |
| Datatype | Compound.RegistryBefore |
| Dataclass | Compound |

## Fields

#### `xdm.target.registry_before.key`

|  |  |
| --- | --- |
| Description | The registry key before the action that is associated with the operation, normalized to standard root key naming conventions. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | HKEY_LOCAL_MACHINE\SOFTWARE\MTG |

#### `xdm.target.registry_before.value`

|  |  |
| --- | --- |
| Description | The registry value before the action that is associated with the operation. Registry values are similar to files in file systems. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.registry_before.value_type`

|  |  |
| --- | --- |
| Description | The registry value type before the action. |
| Datatype | [`XDM_CONST.REGISTRY_VALUE_TYPE`](../../consts/registry-value-type.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.REGISTRY_VALUE_TYPE_REG_BINARY, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD_LITTLE_ENDIAN, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD_BIG_ENDIAN, XDM_CONST.REGISTRY_VALUE_TYPE_REG_EXPAND_SZ |

#### `xdm.target.registry_before.data`

|  |  |
| --- | --- |
| Description | The data stored in the registry value before the action. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | C:\Windows\system32;C:\Windows; |
