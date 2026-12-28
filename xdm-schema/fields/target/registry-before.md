---
tags:
  - cortex-xsiam
---

# xdm.target.registry\_before

before the action.

|           |                         |
| --------- | ----------------------- |
| Datatype  | Compound.RegistryBefore |
| Dataclass | Compound                |

## Fields

#### `xdm.target.registry_before.key`

|             |                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Description | The registry key before the action that is associated with the operation, normalized to standard root key naming conventions. |
| Datatype    | String                                                                                                                        |
| Dataclass   | Scalar                                                                                                                        |
| Examples    | HKEY\_LOCAL\_MACHINE\SOFTWARE\MTG                                                                                             |

#### `xdm.target.registry_before.value`

|             |                                                                                                                                   |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Description | The registry value before the action that is associated with the operation. Registry values are similar to files in file systems. |
| Datatype    | String                                                                                                                            |
| Dataclass   | Scalar                                                                                                                            |

#### `xdm.target.registry_before.value_type`

|             |                                                                                                                                                                                                                                                                         |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The registry value type before the action.                                                                                                                                                                                                                              |
| Datatype    | [`XDM_CONST.REGISTRY_VALUE_TYPE`](../../consts/registry-value-type)                                                                                                                                                                                                     |
| Dataclass   | Scalar                                                                                                                                                                                                                                                                  |
| Examples    | XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_BINARY, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_LITTLE\_ENDIAN, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_DWORD\_BIG\_ENDIAN, XDM\_CONST.REGISTRY\_VALUE\_TYPE\_REG\_EXPAND\_SZ |

#### `xdm.target.registry_before.data`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The data stored in the registry value before the action. |
| Datatype    | String                                                   |
| Dataclass   | Scalar                                                   |
| Examples    | C:\Windows\system32;C:\Windows;                          |
