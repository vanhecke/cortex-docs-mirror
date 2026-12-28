---
tags:
  - cortex-xsiam
---

# xdm.network.ldap

LDAP (Lightweight Directory Access Protocol) specific fields.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.Ldap |
| Dataclass | Compound      |

## Fields

#### `xdm.network.ldap.operation`

|             |                                                                                                                                                                                                                                    |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The LDAP operation type.                                                                                                                                                                                                           |
| Datatype    | [`XDM_CONST.LDAP_OPERATION`](../../consts/ldap-operation)                                                                                                                                                                          |
| Dataclass   | Scalar                                                                                                                                                                                                                             |
| Examples    | XDM\_CONST.LDAP\_OPERATION\_BIND\_REQUEST, XDM\_CONST.LDAP\_OPERATION\_BIND\_RESPONSE, XDM\_CONST.LDAP\_OPERATION\_UNBIND\_REQUEST, XDM\_CONST.LDAP\_OPERATION\_SEARCH\_REQUEST, XDM\_CONST.LDAP\_OPERATION\_SEARCH\_RESULT\_ENTRY |

#### `xdm.network.ldap.scope`

|             |                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------- |
| Description | The search scope in which this operation is performed.                                                              |
| Datatype    | [`XDM_CONST.LDAP_SCOPE`](../../consts/ldap-scope)                                                                   |
| Dataclass   | Scalar                                                                                                              |
| Examples    | XDM\_CONST.LDAP\_SCOPE\_BASE\_OBJECT, XDM\_CONST.LDAP\_SCOPE\_SINGLE\_LEVEL, XDM\_CONST.LDAP\_SCOPE\_WHOLE\_SUBTREE |

#### `xdm.network.ldap.filter`

|             |                                                                               |
| ----------- | ----------------------------------------------------------------------------- |
| Description | The filter defining the criteria used to identify entries in search requests. |
| Datatype    | String                                                                        |
| Dataclass   | Scalar                                                                        |

#### `xdm.network.ldap.attributes`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The search attributes related to the operation. |
| Datatype    | String                                          |
| Dataclass   | Array                                           |

#### `xdm.network.ldap.returned_entries`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The number of result entries returned by the operation. |
| Datatype    | Number                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.network.ldap.bind_auth_type`

|             |                                                                                    |
| ----------- | ---------------------------------------------------------------------------------- |
| Description | The authentication type used for the bind operation.                               |
| Datatype    | [`XDM_CONST.LDAP_BIND_AUTH_TYPE`](../../consts/ldap-bind-auth-type)                |
| Dataclass   | Scalar                                                                             |
| Examples    | XDM\_CONST.LDAP\_BIND\_AUTH\_TYPE\_SIMPLE, XDM\_CONST.LDAP\_BIND\_AUTH\_TYPE\_SASL |
