# xdm.target.asn

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.asn
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/asn
Products: cortex-xsiam
The target IP address.

|  |  |
| --- | --- |
| Datatype | Compound.Asn |
| Dataclass | Compound |

## Fields

#### `xdm.target.asn.as_number`

|  |  |
| --- | --- |
| Description | The autonomous system number (ASN) of the target IP address (auto-enriched field). |
| Datatype | Number |
| Dataclass | Scalar |
| Examples | 54538 |

#### `xdm.target.asn.as_name`

|  |  |
| --- | --- |
| Description | The autonomous system name of the target IP address (auto-enriched field). |
| Datatype | String |
| Dataclass | Scalar |
| Examples | PALO ALTO NETWORKS |

#### `xdm.target.asn.isp`

|  |  |
| --- | --- |
| Description | The autonomous system ISP name of the target IP address. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.asn.domain`

|  |  |
| --- | --- |
| Description | The autonomous system domain name of the target IP address |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.asn.is_proxy`

|  |  |
| --- | --- |
| Description | Indicates whether or not the the autonomous system of the target IP address is a proxy/VPN address (auto-enriched field). |
| Datatype | Boolean |
| Dataclass | Scalar |
