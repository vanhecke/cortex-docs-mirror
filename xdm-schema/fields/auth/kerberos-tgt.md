---
tags:
  - cortex-xsiam
---

# xdm.auth.kerberos\_tgt

Kerberos protocol specific fields.

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.KerberosTgt |
| Dataclass | Compound             |

## Fields

#### `xdm.auth.kerberos_tgt.msg_type`

|             |                                                                                                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Kerberos 5 message type assigned numbers.                                                                                                                                                                     |
| Datatype    | [`XDM_CONST.KERBEROS_MSG_TYPE`](../../consts/kerberos-msg-type)                                                                                                                                               |
| Dataclass   | Scalar                                                                                                                                                                                                        |
| Examples    | XDM\_CONST.KERBEROS\_MSG\_TYPE\_AS\_REQ, XDM\_CONST.KERBEROS\_MSG\_TYPE\_AS\_REP, XDM\_CONST.KERBEROS\_MSG\_TYPE\_TGS\_REQ, XDM\_CONST.KERBEROS\_MSG\_TYPE\_TGS\_REP, XDM\_CONST.KERBEROS\_MSG\_TYPE\_AP\_REQ |

#### `xdm.auth.kerberos_tgt.spn_type`

|             |                                                                                                                                                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The type of the requested service principal.                                                                                                                                                                                                     |
| Datatype    | [`XDM_CONST.KERBEROS_PRINCIPAL_TYPE`](../../consts/kerberos-principal-type)                                                                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                                                                                                           |
| Examples    | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_UNKNOWN, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_PRINCIPAL, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_INST, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_HST, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_XHST |

#### `xdm.auth.kerberos_tgt.spn_values`

|             |                                    |
| ----------- | ---------------------------------- |
| Description | The service names being requested. |
| Datatype    | String                             |
| Dataclass   | Array                              |

#### `xdm.auth.kerberos_tgt.cname_type`

|             |                                                                                                                                                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The client principal type.                                                                                                                                                                                                                       |
| Datatype    | [`XDM_CONST.KERBEROS_PRINCIPAL_TYPE`](../../consts/kerberos-principal-type)                                                                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                                                                                                           |
| Examples    | XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_UNKNOWN, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_PRINCIPAL, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_INST, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_HST, XDM\_CONST.KERBEROS\_PRINCIPAL\_TYPE\_SRV\_XHST |

#### `xdm.auth.kerberos_tgt.cname_values`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The client principal names being requested. |
| Datatype    | String                                      |
| Dataclass   | Array                                       |

#### `xdm.auth.kerberos_tgt.kdc_options`

|             |                                                                                                                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The key distribution center options.                                                                                                                                                                                         |
| Datatype    | [`XDM_CONST.KERBEROS_KDC_OPTION`](../../consts/kerberos-kdc-option)                                                                                                                                                          |
| Dataclass   | Scalar                                                                                                                                                                                                                       |
| Examples    | XDM\_CONST.KERBEROS\_KDC\_OPTION\_RESERVED, XDM\_CONST.KERBEROS\_KDC\_OPTION\_FORWARDABLE, XDM\_CONST.KERBEROS\_KDC\_OPTION\_FORWARDED, XDM\_CONST.KERBEROS\_KDC\_OPTION\_PROXIABLE, XDM\_CONST.KERBEROS\_KDC\_OPTION\_PROXY |

#### `xdm.auth.kerberos_tgt.ticket_expiration`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The time remaining until the ticket expires in seconds. |
| Datatype    | Number                                                  |
| Dataclass   | Scalar                                                  |
| Unit        | Seconds                                                 |

#### `xdm.auth.kerberos_tgt.renew_ticket_expiration`

|             |                                                                 |
| ----------- | --------------------------------------------------------------- |
| Description | The time remaining until the ticket renewal expires in seconds. |
| Datatype    | Number                                                          |
| Dataclass   | Scalar                                                          |
| Unit        | Seconds                                                         |

#### `xdm.auth.kerberos_tgt.encryption_type`

|             |                                                                                                                                                                                                                                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The encryption type.                                                                                                                                                                                                                                                          |
| Datatype    | [`XDM_CONST.KERBEROS_ENCRYPTION_TYPE`](../../consts/kerberos-encryption-type)                                                                                                                                                                                                 |
| Dataclass   | Scalar                                                                                                                                                                                                                                                                        |
| Examples    | XDM\_CONST.KERBEROS\_ENCRYPTION\_TYPE\_DES\_CBC\_CRC, XDM\_CONST.KERBEROS\_ENCRYPTION\_TYPE\_DES\_CBC\_MD4, XDM\_CONST.KERBEROS\_ENCRYPTION\_TYPE\_DES\_CBC\_MD5, XDM\_CONST.KERBEROS\_ENCRYPTION\_TYPE\_DES\_CBC\_RAW, XDM\_CONST.KERBEROS\_ENCRYPTION\_TYPE\_DES3\_CBC\_MD5 |

#### `xdm.auth.kerberos_tgt.padata_type`

|             |                                                                                                                                                                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Pre-authentication data types.                                                                                                                                                                                                   |
| Datatype    | [`XDM_CONST.KERBEROS_PA_TYPE`](../../consts/kerberos-pa-type)                                                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                                                                                                           |
| Examples    | XDM\_CONST.KERBEROS\_PA\_TYPE\_TGS\_REQ, XDM\_CONST.KERBEROS\_PA\_TYPE\_ENC\_TIMESTAMP, XDM\_CONST.KERBEROS\_PA\_TYPE\_PW\_SALT, XDM\_CONST.KERBEROS\_PA\_TYPE\_ENC\_UNIX\_TIME, XDM\_CONST.KERBEROS\_PA\_TYPE\_SANDIA\_SECUREID |

#### `xdm.auth.kerberos_tgt.padata_prefix`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | Pre-authentication data that contains a PA-PAC-REQUEST structure. |
| Datatype    | String                                                            |
| Dataclass   | Scalar                                                            |

#### `xdm.auth.kerberos_tgt.ticket_prefix`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The prefix of the service principal's ticket. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |

#### `xdm.auth.kerberos_tgt.error_code`

|             |                                                                                                                                                                                                                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Kerberos error code.                                                                                                                                                                                                                                                                     |
| Datatype    | [`XDM_CONST.KERBEROS_ERROR_CODE`](../../consts/kerberos-error-code)                                                                                                                                                                                                                      |
| Dataclass   | Scalar                                                                                                                                                                                                                                                                                   |
| Examples    | XDM\_CONST.KERBEROS\_ERROR\_CODE\_ERR\_KDC\_NONE, XDM\_CONST.KERBEROS\_ERROR\_CODE\_ERR\_KDC\_NAME\_EXP, XDM\_CONST.KERBEROS\_ERROR\_CODE\_ERR\_KDC\_SERVICE\_EXP, XDM\_CONST.KERBEROS\_ERROR\_CODE\_ERR\_KDC\_BAD\_PVNO, XDM\_CONST.KERBEROS\_ERROR\_CODE\_ERR\_KDC\_C\_OLD\_MAST\_KVNO |
