---
tags:
  - cortex-xsiam
---

# xdm.network.tls.client\_certificate.subject\_details

The client certificate.

|           |                         |
| --------- | ----------------------- |
| Datatype  | Compound.SubjectDetails |
| Dataclass | Compound                |

## Fields

#### `xdm.network.tls.client_certificate.subject_details.org`

|             |                                               |
| ----------- | --------------------------------------------- |
| Description | The organization for the certificate subject. |
| Datatype    | String                                        |
| Dataclass   | Scalar                                        |
| Examples    | ToysRUs (Canada) Ltd., Palo Alto Networks     |

#### `xdm.network.tls.client_certificate.subject_details.org_unit`

|             |                                                      |
| ----------- | ---------------------------------------------------- |
| Description | The organizational unit for the certificate subject. |
| Datatype    | String                                               |
| Dataclass   | Scalar                                               |
| Examples    | Toys R Us Canada                                     |

#### `xdm.network.tls.client_certificate.subject_details.country`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The country code associated with the certificate subject. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |
| Examples    | CA, US                                                    |

#### `xdm.network.tls.client_certificate.subject_details.alternative_names`

|             |                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------- |
| Description | Additional host names for an SSL certificate.                                               |
| Datatype    | String                                                                                      |
| Dataclass   | Array                                                                                       |
| Examples    | azawzebracon01.centralus.cloudapp.azure.com, \*.azawzebracon01.centralus.cloudapp.azure.com |
