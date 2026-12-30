# xdm.network.dns.dns_question

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.dns > xdm.network.dns.dns_question
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/dns/dns-question
Products: cortex-xsiam
A DNS query is a demand for information sent from a user'scomputer (DNS client) to a DNS server.

|  |  |
| --- | --- |
| Datatype | Compound.DnsQuestion |
| Dataclass | Compound |

## Fields

#### `xdm.network.dns.dns_question.name`

|  |  |
| --- | --- |
| Description | The domain name. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.network.dns.dns_question.type`

|  |  |
| --- | --- |
| Description | The code specifying the type of query. |
| Datatype | [`XDM_CONST.DNS_RECORD_TYPE`](../../../consts/dns-record-type.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.DNS_RECORD_TYPE_A, XDM_CONST.DNS_RECORD_TYPE_AAAA, XDM_CONST.DNS_RECORD_TYPE_AFSDB, XDM_CONST.DNS_RECORD_TYPE_APL, XDM_CONST.DNS_RECORD_TYPE_CAA |

#### `xdm.network.dns.dns_question.class`

|  |  |
| --- | --- |
| Description | The code specifying the class of the query. |
| Datatype | Number |
| Dataclass | Scalar |
