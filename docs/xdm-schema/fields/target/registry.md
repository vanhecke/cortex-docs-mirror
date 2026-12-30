# xdm.target.registry

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.registry
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/registry
Products: cortex-xsiam
A registry contains information, settings, options, and other values for programs and hardware installed on all versions of Microsoft Windows operating systems.

|  |  |
| --- | --- |
| Datatype | Compound.Registry |
| Dataclass | Compound |

## Fields

#### `xdm.target.registry.key`

|  |  |
| --- | --- |
| Description | The registry key that is associated with the operation, normalized to standard root key naming conventions. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | HKEY_LOCAL_MACHINE\SOFTWARE\MTG |

#### `xdm.target.registry.value`

|  |  |
| --- | --- |
| Description | The registry value that is associated with the operation. Registry values are similar to files in file systems. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.registry.value_type`

|  |  |
| --- | --- |
| Description | The registry value type. |
| Datatype | [`XDM_CONST.REGISTRY_VALUE_TYPE`](../../consts/registry-value-type.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.REGISTRY_VALUE_TYPE_REG_BINARY, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD_LITTLE_ENDIAN, XDM_CONST.REGISTRY_VALUE_TYPE_REG_DWORD_BIG_ENDIAN, XDM_CONST.REGISTRY_VALUE_TYPE_REG_EXPAND_SZ |

#### `xdm.target.registry.data`

|  |  |
| --- | --- |
| Description | The data stored in the registry value. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | C:\Windows\system32;C:\Windows; |
