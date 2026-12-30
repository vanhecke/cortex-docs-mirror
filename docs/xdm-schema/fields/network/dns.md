# xdm.network.dns

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.dns
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/dns
Products: cortex-xsiam
Domain Name System (DNS) specific fields.

|  |  |
| --- | --- |
| Datatype | Compound.Dns |
| Dataclass | Compound |

## Field groups

* [`xdm.network.dns.dns_question`](dns/dns-question.md)
* [`xdm.network.dns.dns_resource_record`](dns/dns-resource-record.md)

## Fields

#### `xdm.network.dns.is_response`

|  |  |
| --- | --- |
| Description | Whether the event is a DNS response. See QR field from RFC1035. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.network.dns.opcode`

|  |  |
| --- | --- |
| Description | The DNS OpCode used to specify the type of DNS query (e.g. QUERY, IQUERY, STATUS, etc.). |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.network.dns.authoritative`

|  |  |
| --- | --- |
| Description | Other DNS header flags. See RFC1035, section 4.1.1. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.network.dns.is_truncated`

|  |  |
| --- | --- |
| Description | Whether the DNS response is truncated. |
| Datatype | Boolean |
| Dataclass | Scalar |

#### `xdm.network.dns.response_code`

|  |  |
| --- | --- |
| Description | Response code. See RCODE from RFC1035. |
| Datatype | [`XDM_CONST.DNS_RESPONSE_CODE`](../../consts/dns-response-code.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.DNS_RESPONSE_CODE_NO_ERROR, XDM_CONST.DNS_RESPONSE_CODE_FORMAT_ERROR, XDM_CONST.DNS_RESPONSE_CODE_SERVER_FAILURE, XDM_CONST.DNS_RESPONSE_CODE_NON_EXISTENT_DOMAIN, XDM_CONST.DNS_RESPONSE_CODE_NOT_IMPLEMENTED |
