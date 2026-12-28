---
tags:
  - cortex-xsiam
---

# xdm.target.registry

A registry contains information, settings, options, and other values for programs and hardware installed on all versions of Microsoft Windows operating systems.

|           |                   |
| --------- | ----------------- |
| Datatype  | Compound.Registry |
| Dataclass | Compound          |

## Fields

#### `xdm.target.registry.key`

|             |                                                                                                             |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| Description | The registry key that is associated with the operation, normalized to standard root key naming conventions. |
| Datatype    | String                                                                                                      |
| Dataclass   | Scalar                                                                                                      |
| Examples    | HKEY\_LOCAL\_MACHINE\SOFTWARE\MTG                                                                           |

#### `xdm.target.registry.value`

|             |                                                                                                                 |
| ----------- | --------------------------------------------------------------------------------------------------------------- |
| Description | The registry value that is associated with the operation. Registry values are similar to files in file systems. |
| Datatype    | String                                                                                                          |
| Dataclass   | Scalar                                                                                                          |

#### `xdm.target.registry.value_type`

|             |                                                                                                                                                                                                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The registry value type.                                                                                                                                                                                                                                                |
| Datatype    | [`XDM_CONST.REGISTRY_VALUE_TYPE`](../../consts/registry-value-type)                                                                                                                                                                                                     |
| Dataclass   | Scalar                                                                                                                                                                                                                                                                  |
| Examples    | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_BINARY, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_LITTLE\_ENDIAN, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_BIG\_ENDIAN, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_EXPAND\_SZ |

#### `xdm.target.registry.data`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The data stored in the registry value. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |
| Examples    | C:\Windows\system32;C:\Windows;        |
