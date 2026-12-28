---
tags:
  - cortex-xsiam
---

# xdm.target

Information about the target of the activity

## Field groups

* [`xdm.target.host`](target/host)
* [`xdm.target.agent`](target/agent)
* [`xdm.target.identity`](target/identity)
* [`xdm.target.user`](target/user)
* [`xdm.target.location`](target/location)
* [`xdm.target.process`](target/process)
* [`xdm.target.application`](target/application)
* [`xdm.target.asn`](target/asn)
* [`xdm.target.cloud`](target/cloud)
* [`xdm.target.module`](target/module)
* [`xdm.target.registry`](target/registry)
* [`xdm.target.registry_before`](target/registry-before)
* [`xdm.target.file`](target/file)
* [`xdm.target.file_before`](target/file-before)
* [`xdm.target.resource`](target/resource)
* [`xdm.target.resource_before`](target/resource-before)
* [`xdm.target.virtualization`](target/virtualization)

## Fields

#### `xdm.target.ipv4`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The target IPv4 address of the activity. |
| Datatype    | IPv4                                     |
| Dataclass   | Scalar                                   |

#### `xdm.target.ipv6`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The target IPv6 address of the activity. |
| Datatype    | IPv6                                     |
| Dataclass   | Scalar                                   |

#### `xdm.target.is_internal_ip`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | Whether the target IP address is internal (auto-enriched field). |
| Datatype    | Boolean                                                          |
| Dataclass   | Scalar                                                           |

#### `xdm.target.port`

|             |                  |
| ----------- | ---------------- |
| Description | The target port. |
| Datatype    | Number           |
| Dataclass   | Scalar           |

#### `xdm.target.sent_bytes`

|             |                                                          |
| ----------- | -------------------------------------------------------- |
| Description | The amount of bytes transmitted back by the target host. |
| Datatype    | Number                                                   |
| Dataclass   | Scalar                                                   |
| Unit        | Bytes                                                    |

#### `xdm.target.sent_packets`

|             |                                                            |
| ----------- | ---------------------------------------------------------- |
| Description | The amount of packets transmitted back by the target host. |
| Datatype    | Number                                                     |
| Dataclass   | Scalar                                                     |

#### `xdm.target.interface`

|             |                                                         |
| ----------- | ------------------------------------------------------- |
| Description | The target interface address (usually the MAC address). |
| Datatype    | String                                                  |
| Dataclass   | Scalar                                                  |

#### `xdm.target.zone`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The region/zone of the target host. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |

#### `xdm.target.subnet`

|             |                                                        |
| ----------- | ------------------------------------------------------ |
| Description | The subnet of the target IP address, in CIDR notation. |
| Datatype    | String                                                 |
| Dataclass   | Scalar                                                 |
| Examples    | 198.51.100.0/22, 2001:db8::/48                         |

#### `xdm.target.vlan`

|             |                              |
| ----------- | ---------------------------- |
| Description | The VLAN of the target host. |
| Datatype    | Number                       |
| Dataclass   | Scalar                       |

#### `xdm.target.domain`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The domain that the client tried to access. |
| Datatype    | String                                      |
| Dataclass   | Scalar                                      |

#### `xdm.target.url`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The URL that the client tried to access. |
| Datatype    | String                                   |
| Dataclass   | Scalar                                   |
