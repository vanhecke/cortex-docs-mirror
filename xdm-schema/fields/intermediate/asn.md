---
tags:
  - cortex-xsiam
---

# xdm.intermediate.asn

The intermediate IP address.

|           |              |
| --------- | ------------ |
| Datatype  | Compound.Asn |
| Dataclass | Compound     |

## Fields

#### `xdm.intermediate.asn.as_number`

|             |                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------- |
| Description | The autonomous system number (ASN) of the intermediate IP address (auto-enriched field). |
| Datatype    | Number                                                                                   |
| Dataclass   | Scalar                                                                                   |
| Examples    | 54538                                                                                    |

#### `xdm.intermediate.asn.as_name`

|             |                                                                                  |
| ----------- | -------------------------------------------------------------------------------- |
| Description | The autonomous system name of the intermediate IP address (auto-enriched field). |
| Datatype    | String                                                                           |
| Dataclass   | Scalar                                                                           |
| Examples    | PALO ALTO NETWORKS                                                               |

#### `xdm.intermediate.asn.isp`

|             |                                                                |
| ----------- | -------------------------------------------------------------- |
| Description | The autonomous system ISP name of the intermediate IP address. |
| Datatype    | String                                                         |
| Dataclass   | Scalar                                                         |

#### `xdm.intermediate.asn.domain`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The autonomous system domain name of the intermediate IP address |
| Datatype    | String                                                           |
| Dataclass   | Scalar                                                           |

#### `xdm.intermediate.asn.is_proxy`

|             |                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Description | Indicates whether or not the the autonomous system of the intermediate IP address is a proxy/VPN address (auto-enriched field). |
| Datatype    | Boolean                                                                                                                         |
| Dataclass   | Scalar                                                                                                                          |
