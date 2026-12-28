---
tags:
  - cortex-xsiam
---

# xdm.network.dns

Domain Name System (DNS) specific fields.

|           |              |
| --------- | ------------ |
| Datatype  | Compound.Dns |
| Dataclass | Compound     |

## Field groups

* [`xdm.network.dns.dns_question`](dns/dns-question)
* [`xdm.network.dns.dns_resource_record`](dns/dns-resource-record)

## Fields

#### `xdm.network.dns.is_response`

|             |                                                                 |
| ----------- | --------------------------------------------------------------- |
| Description | Whether the event is a DNS response. See QR field from RFC1035. |
| Datatype    | Boolean                                                         |
| Dataclass   | Scalar                                                          |

#### `xdm.network.dns.opcode`

|             |                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------- |
| Description | The DNS OpCode used to specify the type of DNS query (e.g. QUERY, IQUERY, STATUS, etc.). |
| Datatype    | Number                                                                                   |
| Dataclass   | Scalar                                                                                   |

#### `xdm.network.dns.authoritative`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | Other DNS header flags. See RFC1035, section 4.1.1. |
| Datatype    | Boolean                                             |
| Dataclass   | Scalar                                              |

#### `xdm.network.dns.is_truncated`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | Whether the DNS response is truncated. |
| Datatype    | Boolean                                |
| Dataclass   | Scalar                                 |

#### `xdm.network.dns.response_code`

|             |                                                                                                                                                                                                                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Response code. See RCODE from RFC1035.                                                                                                                                                                                                             |
| Datatype    | [`XDM_CONST.DNS_RESPONSE_CODE`](../../consts/dns-response-code)                                                                                                                                                                                    |
| Dataclass   | Scalar                                                                                                                                                                                                                                             |
| Examples    | XDM\_CONST.DNS\_RESPONSE\_CODE\_NO\_ERROR, XDM\_CONST.DNS\_RESPONSE\_CODE\_FORMAT\_ERROR, XDM\_CONST.DNS\_RESPONSE\_CODE\_SERVER\_FAILURE, XDM\_CONST.DNS\_RESPONSE\_CODE\_NON\_EXISTENT\_DOMAIN, XDM\_CONST.DNS\_RESPONSE\_CODE\_NOT\_IMPLEMENTED |
