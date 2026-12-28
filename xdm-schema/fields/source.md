---
tags:
  - cortex-xsiam
---

# xdm.source

Information about the source of the activity

## Field groups

* [`xdm.source.host`](source/host)
* [`xdm.source.agent`](source/agent)
* [`xdm.source.identity`](source/identity)
* [`xdm.source.user`](source/user)
* [`xdm.source.location`](source/location)
* [`xdm.source.process`](source/process)
* [`xdm.source.application`](source/application)
* [`xdm.source.asn`](source/asn)
* [`xdm.source.cloud`](source/cloud)
* [`xdm.source.virtualization`](source/virtualization)

## Fields

#### `xdm.source.user_agent`

|             |                        |
| ----------- | ---------------------- |
| Description | The source user-agent. |
| Datatype    | String                 |
| Dataclass   | Scalar                 |

#### `xdm.source.ipv4`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The source IPv4 address of the activity. |
| Datatype    | IPv4                                     |
| Dataclass   | Scalar                                   |

#### `xdm.source.ipv6`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The source IPv6 address of the activity. |
| Datatype    | IPv6                                     |
| Dataclass   | Scalar                                   |

#### `xdm.source.is_internal_ip`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | Whether the source IP address is internal (auto-enriched field). |
| Datatype    | Boolean                                                          |
| Dataclass   | Scalar                                                           |

#### `xdm.source.port`

|             |                  |
| ----------- | ---------------- |
| Description | The source port. |
| Datatype    | Number           |
| Dataclass   | Scalar           |

#### `xdm.source.sent_bytes`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The amount of bytes transmitted by the source host. |
| Datatype    | Number                                              |
| Dataclass   | Scalar                                              |
| Unit        | Bytes                                               |

#### `xdm.source.sent_packets`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | The amount of packets transmitted by the source host. |
| Datatype    | Number                                                |
| Dataclass   | Scalar                                                |

#### `xdm.source.interface`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The source interface address (usually the MAC address). |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.source.zone`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The region/zone of the source host. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |

#### `xdm.source.subnet`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The subnet of the source IP address, in CIDR notation. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |
| Examples    | 198.51.100.0/22, 2001:db8::/48                         |

#### `xdm.source.vlan`

|             |                              |
| ----------- | ---------------------------- |
| Description | The VLAN of the source host. |
| Datatype    | Number                       |
| Dataclass   | Scalar                       |
