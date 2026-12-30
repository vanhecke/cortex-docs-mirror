# xdm.network.tls.client_certificate.issuer_details

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.tls > xdm.network.tls.client_certificate > xdm.network.tls.client_certificate.issuer_details
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/tls/client-certificate/issuer-details
Products: cortex-xsiam
The client certificate.

|  |  |
| --- | --- |
| Datatype | Compound.IssuerDetails |
| Dataclass | Compound |

## Fields

#### `xdm.network.tls.client_certificate.issuer_details.name`

|  |  |
| --- | --- |
| Description | The name for the certificate issuer. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | C=US,O=Symantec Corporation,OU=Symantec Trust Network,CN=Symantec Class 3 Secure Server CA - G4 |

#### `xdm.network.tls.client_certificate.issuer_details.org`

|  |  |
| --- | --- |
| Description | The organization for the certificate issuer. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | VeriSign, Inc., Symantec Corporation |

#### `xdm.network.tls.client_certificate.issuer_details.org_unit`

|  |  |
| --- | --- |
| Description | The organizational unit for the certificate issuer. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | Symantec Corporation |

#### `xdm.network.tls.client_certificate.issuer_details.country`

|  |  |
| --- | --- |
| Description | The country code associated with the certificate issuer. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | CA, US |
