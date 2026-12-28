---
tags:
  - cortex-xsiam
---

# xdm.logon

Fields related to a logon attempt.

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Logon |
| Dataclass | Compound       |

## Fields

#### `xdm.logon.type`

|             |                                                                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | A numeric value that indicates the type of logon session. See https://docs.microsoft.com/en-us/windows/win32/cimwin32prov/win32-logonsession.                       |
| Datatype    | [`XDM_CONST.LOGON_TYPE`](../consts/logon-type)                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                              |
| Examples    | XDM\_CONST.LOGON\_TYPE\_INTERACTIVE, XDM\_CONST.LOGON\_TYPE\_NETWORK, XDM\_CONST.LOGON\_TYPE\_BATCH, XDM\_CONST.LOGON\_TYPE\_SERVICE, XDM\_CONST.LOGON\_TYPE\_PROXY |

#### `xdm.logon.assigned_rights`

|             |                                                                                                                                                                                                                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | A list of assigned user rights. See https://docs.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment.                                                                                                                                                                                 |
| Datatype    | [`XDM_CONST.LOGON_ASSIGNED_RIGHT`](../consts/logon-assigned-right)                                                                                                                                                                                                                                                                       |
| Dataclass   | Array                                                                                                                                                                                                                                                                                                                                    |
| Examples    | XDM\_CONST.LOGON\_ASSIGNED\_RIGHT\_SE\_TRUSTED\_CRED\_MAN\_ACCESS\_PRIVILEGE, XDM\_CONST.LOGON\_ASSIGNED\_RIGHT\_SE\_NETWORK\_LOGON\_RIGHT, XDM\_CONST.LOGON\_ASSIGNED\_RIGHT\_SE\_TCB\_PRIVILEGE, XDM\_CONST.LOGON\_ASSIGNED\_RIGHT\_SE\_MACHINE\_ACCOUNT\_PRIVILEGE, XDM\_CONST.LOGON\_ASSIGNED\_RIGHT\_SE\_INCREASE\_QUOTA\_PRIVILEGE |

#### `xdm.logon.logon_guid`

|             |                                |
| ----------- | ------------------------------ |
| Description | The GUID of the logon request. |
| Datatype    | String                         |
| Dataclass   | Scalar                         |

#### `xdm.logon.is_elevated`

|             |                                                                 |
| ----------- | --------------------------------------------------------------- |
| Description | Whether the logon is elevated and has administrator privileges. |
| Datatype    | Boolean                                                         |
| Dataclass   | Scalar                                                          |

#### `xdm.logon.is_virtual_account`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | Whether the logon account is a virtual account. |
| Datatype    | Boolean                                         |
| Dataclass   | Scalar                                          |

#### `xdm.logon.is_restricted_admin_mode`

|             |                                                                                                                                               |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Only populated for RemoteInteractive logon type sessions. Indicates whether the credentials provided were passed using Restricted Admin mode. |
| Datatype    | Boolean                                                                                                                                       |
| Dataclass   | Scalar                                                                                                                                        |

#### `xdm.logon.impersonation_level`

|             |                                                                                                                                                                                                                                                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | Impersonation is the ability of a thread to execute in a security context that is different from the context of the process that owns the thread. When running in the client's security context, the server 'is' the client, to some degree. See https://docs.microsoft.com/en-us/windows/win32/com/impersonation-levels |
| Datatype    | [`XDM_CONST.LOGON_IMPERSONATION_LEVEL`](../consts/logon-impersonation-level)                                                                                                                                                                                                                                             |
| Dataclass   | Scalar                                                                                                                                                                                                                                                                                                                   |
| Examples    | XDM\_CONST.LOGON\_IMPERSONATION\_LEVEL\_ANONYMOUS, XDM\_CONST.LOGON\_IMPERSONATION\_LEVEL\_IDENTIFICATION, XDM\_CONST.LOGON\_IMPERSONATION\_LEVEL\_IMPERSONATION, XDM\_CONST.LOGON\_IMPERSONATION\_LEVEL\_DELEGATION                                                                                                     |

#### `xdm.logon.package_name`

|             |                                  |
| ----------- | -------------------------------- |
| Description | The authentication package used. |
| Datatype    | String                           |
| Dataclass   | Scalar                           |

#### `xdm.logon.fingerprint`

|             |                                 |
| ----------- | ------------------------------- |
| Description | The authentication fingerprint. |
| Datatype    | String                          |
| Dataclass   | Scalar                          |
