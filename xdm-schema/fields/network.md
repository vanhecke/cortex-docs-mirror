---
tags:
  - cortex-xsiam
---

# xdm.network

Event fields used to define metadata about network information seen in a typical OSI layer. This includes data from network monitoring device/application (NSM, Firewall, IPS, IDS, etc); cloud NetFlow; and network information from endpoints.

## Field groups

* [`xdm.network.icmp`](network/icmp)
* [`xdm.network.dhcp`](network/dhcp)
* [`xdm.network.dns`](network/dns)
* [`xdm.network.http`](network/http)
* [`xdm.network.tls`](network/tls)
* [`xdm.network.dcerpc`](network/dcerpc)
* [`xdm.network.ldap`](network/ldap)
* [`xdm.network.vpn`](network/vpn)
* [`xdm.network.browser`](network/browser)

## Fields

#### `xdm.network.session_id`

|             |             |
| ----------- | ----------- |
| Description | Session ID. |
| Datatype    | String      |
| Dataclass   | Scalar      |

#### `xdm.network.ip_protocol`

|             |                                                                                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The transport layer in the OSI model. Also known as IP Protocol.                                                                                         |
| Datatype    | [`XDM_CONST.IP_PROTOCOL`](../consts/ip-protocol)                                                                                                         |
| Dataclass   | Scalar                                                                                                                                                   |
| Examples    | XDM\_CONST.IP\_PROTOCOL\_HOPOPT, XDM\_CONST.IP\_PROTOCOL\_ICMP, XDM\_CONST.IP\_PROTOCOL\_IGMP, XDM\_CONST.IP\_PROTOCOL\_GGP, XDM\_CONST.IP\_PROTOCOL\_IP |

#### `xdm.network.protocol_layers`

|             |                                                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| Description | The network protocols arranged by layers where the highest layer is last. For example, \[IP, TCP, TLS, HTTP, INSTAGRAM]. |
| Datatype    | String                                                                                                                   |
| Dataclass   | Array                                                                                                                    |

#### `xdm.network.application_protocol`

|             |                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| Description | Layer 7 (application) in the OSI model. Use https://applipedia.paloaltonetworks.com/ for app standardization. |
| Datatype    | String                                                                                                        |
| Dataclass   | Scalar                                                                                                        |

#### `xdm.network.application_protocol_category`

|             |                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| Description | The category of the Layer 7 (application) protocol. Use https://applipedia.paloaltonetworks.com/ for app standardization. |
| Datatype    | String                                                                                                                    |
| Dataclass   | Scalar                                                                                                                    |

#### `xdm.network.application_protocol_subcategory`

|             |                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Description | The subcategory of the Layer 7 (application) protocol. Use https://applipedia.paloaltonetworks.com/ for app standardization. |
| Datatype    | String                                                                                                                       |
| Dataclass   | Scalar                                                                                                                       |

#### `xdm.network.rule`

|             |                                                                  |
| ----------- | ---------------------------------------------------------------- |
| Description | The name or ID of the rule by which the observer decided to act. |
| Datatype    | String                                                           |
| Dataclass   | Scalar                                                           |
