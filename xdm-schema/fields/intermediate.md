---
tags:
  - cortex-xsiam
---

# xdm.intermediate

Information about intermediate entity, such as NAT/VPN/PROXY

## Field groups

* [`xdm.intermediate.host`](intermediate/host)
* [`xdm.intermediate.location`](intermediate/location)
* [`xdm.intermediate.agent`](intermediate/agent)
* [`xdm.intermediate.identity`](intermediate/identity)
* [`xdm.intermediate.user`](intermediate/user)
* [`xdm.intermediate.process`](intermediate/process)
* [`xdm.intermediate.application`](intermediate/application)
* [`xdm.intermediate.asn`](intermediate/asn)
* [`xdm.intermediate.cloud`](intermediate/cloud)

## Fields

#### `xdm.intermediate.user_agent`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | The user-agent of the intermediate device. |
| Datatype    | String                                     |
| Dataclass   | Scalar                                     |

#### `xdm.intermediate.ipv4`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The intermediate IPv4 address of the activity. |
| Datatype    | IPv4                                           |
| Dataclass   | Scalar                                         |

#### `xdm.intermediate.ipv6`

|             |                                                |
| ----------- | ---------------------------------------------- |
| Description | The intermediate IPv6 address of the activity. |
| Datatype    | IPv6                                           |
| Dataclass   | Scalar                                         |

#### `xdm.intermediate.is_internal_ip`

|             |                                                                        |
| ----------- | ---------------------------------------------------------------------- |
| Description | Whether the intermediate IP address is internal (auto-enriched field). |
| Datatype    | Boolean                                                                |
| Dataclass   | Scalar                                                                 |

#### `xdm.intermediate.port`

|             |                        |
| ----------- | ---------------------- |
| Description | The intermediate port. |
| Datatype    | Number                 |
| Dataclass   | Scalar                 |

#### `xdm.intermediate.is_proxy`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | Whether the intermediate device is a proxy. |
| Datatype    | Boolean                                     |
| Dataclass   | Scalar                                      |

#### `xdm.intermediate.is_nat`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | Whether the intermediate device is applying NAT. |
| Datatype    | Boolean                                          |
| Dataclass   | Scalar                                           |
