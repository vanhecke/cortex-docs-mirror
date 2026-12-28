---
tags:
  - cortex-xsiam
---

# xdm.auth.ntlm

NTLM (New Technology LAN Manager) protocol specific fields.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.Ntlm |
| Dataclass | Compound      |

## Fields

#### `xdm.auth.ntlm.version`

|             |                            |
| ----------- | -------------------------- |
| Description | The NTLM protocol version. |
| Datatype    | String                     |
| Dataclass   | Scalar                     |

#### `xdm.auth.ntlm.user_name`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The user name provided by the client. |
| Datatype    | String                                |
| Dataclass   | Scalar                                |

#### `xdm.auth.ntlm.hostname`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The host name provided by the client. |
| Datatype    | String                                |
| Dataclass   | Scalar                                |

#### `xdm.auth.ntlm.target`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The NTLM target provided by the server. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.auth.ntlm.domain`

|             |                                         |
| ----------- | --------------------------------------- |
| Description | The domain name provided by the server. |
| Datatype    | String                                  |
| Dataclass   | Scalar                                  |

#### `xdm.auth.ntlm.dns_domain`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The DNS domain name provided by the server. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |

#### `xdm.auth.ntlm.dns_hostname`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The DNS host name name provided by the server. |
| Datatype    | String                                         |
| Dataclass   | Scalar                                         |

#### `xdm.auth.ntlm.dns_three`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The DNS three provided by the server. |
| Datatype    | String                                |
| Dataclass   | Scalar                                |

#### `xdm.auth.ntlm.challenge`

|             |                     |
| ----------- | ------------------- |
| Description | The NTLM challenge. |
| Datatype    | String              |
| Dataclass   | Scalar              |

#### `xdm.auth.ntlm.ntproof`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The proof that the client provided, encoded as Base64. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |
