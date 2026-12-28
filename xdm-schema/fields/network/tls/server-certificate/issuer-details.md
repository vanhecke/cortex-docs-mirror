---
tags:
  - cortex-xsiam
---

# xdm.network.tls.server\_certificate.issuer\_details

The server certificate.

|           |                        |
| --------- | ---------------------- |
| Datatype  | Compound.IssuerDetails |
| Dataclass | Compound               |

## Fields

#### `xdm.network.tls.server_certificate.issuer_details.name`

|             |                                                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Description | The name for the certificate issuer.                                                            |
| Datatype    | String                                                                                          |
| Dataclass   | Scalar                                                                                          |
| Examples    | C=US,O=Symantec Corporation,OU=Symantec Trust Network,CN=Symantec Class 3 Secure Server CA - G4 |

#### `xdm.network.tls.server_certificate.issuer_details.org`

|             |                                              |
| ----------- | -------------------------------------------- |
| Description | The organization for the certificate issuer. |
| Datatype    | String                                       |
| Dataclass   | Scalar                                       |
| Examples    | VeriSign, Inc., Symantec Corporation         |

#### `xdm.network.tls.server_certificate.issuer_details.org_unit`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The organizational unit for the certificate issuer. |
| Datatype    | String                                              |
| Dataclass   | Scalar                                              |
| Examples    | Symantec Corporation                                |

#### `xdm.network.tls.server_certificate.issuer_details.country`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The country code associated with the certificate issuer. |
| Datatype    | String                                                   |
| Dataclass   | Scalar                                                   |
| Examples    | CA, US                                                   |
