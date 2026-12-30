# xdm.target

Path: XSIAM Data Model Schema > XDM Fields > xdm.target
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target
Products: cortex-xsiam
Information about the target of the activity

## Field groups

* [`xdm.target.host`](target/host.md)
* [`xdm.target.agent`](target/agent.md)
* [`xdm.target.identity`](target/identity.md)
* [`xdm.target.user`](target/user.md)
* [`xdm.target.location`](target/location.md)
* [`xdm.target.process`](target/process.md)
* [`xdm.target.application`](target/application.md)
* [`xdm.target.asn`](target/asn.md)
* [`xdm.target.cloud`](target/cloud.md)
* [`xdm.target.module`](target/module.md)
* [`xdm.target.registry`](target/registry.md)
* [`xdm.target.registry_before`](target/registry-before.md)
* [`xdm.target.file`](target/file.md)
* [`xdm.target.file_before`](target/file-before.md)
* [`xdm.target.resource`](target/resource.md)
* [`xdm.target.resource_before`](target/resource-before.md)
* [`xdm.target.virtualization`](target/virtualization.md)

## Fields

#### `xdm.target.ipv4`

|  |  |
| --- | --- |
| Description | The target IPv4 address of the activity. |
| Datatype | IPv4 |
| Dataclass | Scalar |

#### `xdm.target.ipv6`

|  |  |
| --- | --- |
| Description | The target IPv6 address of the activity. |
| Datatype | IPv6 |
| Dataclass | Scalar |

#### `xdm.target.is_internal_ip`

|  |  |
| --- | --- |
| Description | Whether the target IP address is internal (auto-enriched field). |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.target.port`

|  |  |
| --- | --- |
| Description | The target port. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.target.sent_bytes`

|  |  |
| --- | --- |
| Description | The amount of bytes transmitted back by the target host. |
| Datatype | Number |
| Dataclass | Scalar |
| Unit | Bytes |

#### `xdm.target.sent_packets`

|  |  |
| --- | --- |
| Description | The amount of packets transmitted back by the target host. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.target.interface`

|  |  |
| --- | --- |
| Description | The target interface address (usually the MAC address). |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.zone`

|  |  |
| --- | --- |
| Description | The region/zone of the target host. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.subnet`

|  |  |
| --- | --- |
| Description | The subnet of the target IP address, in CIDR notation. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | 198.51.100.0/22, 2001:db8::/48 |

#### `xdm.target.vlan`

|  |  |
| --- | --- |
| Description | The VLAN of the target host. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.target.domain`

|  |  |
| --- | --- |
| Description | The domain that the client tried to access. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.url`

|  |  |
| --- | --- |
| Description | The URL that the client tried to access. |
| Datatype | String |
| Dataclass | Scalar |
