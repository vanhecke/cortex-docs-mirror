---
tags:
  - cortex-xsiam
---

# xdm.network.dhcp

Dynamic Host Configuration Protocol (DHCP) specific fields.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.Dhcp |
| Dataclass | Compound      |

## Fields

#### `xdm.network.dhcp.ciaddr`

|             |                        |
| ----------- | ---------------------- |
| Description | The client IP address. |
| Datatype    | IPv4                   |
| Dataclass   | Scalar                 |

#### `xdm.network.dhcp.yiaddr`

|             |                  |
| ----------- | ---------------- |
| Description | Your IP address. |
| Datatype    | IPv4             |
| Dataclass   | Scalar           |

#### `xdm.network.dhcp.siaddr`

|             |                                              |
| ----------- | -------------------------------------------- |
| Description | The IP address of the next bootstrap server. |
| Datatype    | IPv4                                         |
| Dataclass   | Scalar                                       |

#### `xdm.network.dhcp.giaddr`

|             |                             |
| ----------- | --------------------------- |
| Description | The relay agent IP address. |
| Datatype    | IPv4                        |
| Dataclass   | Scalar                      |

#### `xdm.network.dhcp.chaddr`

|             |                              |
| ----------- | ---------------------------- |
| Description | The client hardware address. |
| Datatype    | String                       |
| Dataclass   | Scalar                       |

#### `xdm.network.dhcp.sname`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | The server name from which the client wishes to boot. |
| Datatype    | String                                                |
| Dataclass   | Scalar                                                |

#### `xdm.network.dhcp.message_type`

|             |                                                                                                                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The DHCP message type.                                                                                                                                                                                                     |
| Datatype    | [`XDM_CONST.DHCP_MESSAGE_TYPE`](../../consts/dhcp-message-type)                                                                                                                                                            |
| Dataclass   | Scalar                                                                                                                                                                                                                     |
| Examples    | XDM\_CONST.DHCP\_MESSAGE\_TYPE\_DHCPDISCOVER, XDM\_CONST.DHCP\_MESSAGE\_TYPE\_DHCPOFFER, XDM\_CONST.DHCP\_MESSAGE\_TYPE\_DHCPREQUEST, XDM\_CONST.DHCP\_MESSAGE\_TYPE\_DHCPDECLINE, XDM\_CONST.DHCP\_MESSAGE\_TYPE\_DHCPACK |

#### `xdm.network.dhcp.lease`

|             |                                                      |
| ----------- | ---------------------------------------------------- |
| Description | The lease time in seconds. See RFC2132, section 9.2. |
| Datatype    | Number                                               |
| Dataclass   | Scalar                                               |
| Unit        | Seconds                                              |

#### `xdm.network.dhcp.client_hostname`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The client hostname. See RFC2132, section 3.14. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |

#### `xdm.network.dhcp.requested_address`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The requested IP address. See RFC2132, section 9.1. |
| Datatype    | String                                              |
| Dataclass   | Scalar                                              |

#### `xdm.network.dhcp.dns_server`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The domain name server. DHCP option 6, See RFC2132. |
| Datatype    | String                                              |
| Dataclass   | Array                                               |

#### `xdm.network.dhcp.wins_server`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | The NetBIOS name server. DHCP option 44. See RFC2132. |
| Datatype    | String                                                |
| Dataclass   | Array                                                 |
