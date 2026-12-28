---
tags:
  - cortex-xsiam
---

# xdm.network.dns.dns\_question

A DNS query is a demand for information sent from a user'scomputer (DNS client) to a DNS server.

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.DnsQuestion |
| Dataclass | Compound             |

## Fields

#### `xdm.network.dns.dns_question.name`

|             |                  |
| ----------- | ---------------- |
| Description | The domain name. |
| Datatype    | String           |
| Dataclass   | Scalar           |

#### `xdm.network.dns.dns_question.type`

|             |                                                                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The code specifying the type of query.                                                                                                                                         |
| Datatype    | [`XDM_CONST.DNS_RECORD_TYPE`](../../../consts/dns-record-type)                                                                                                                 |
| Dataclass   | Scalar                                                                                                                                                                         |
| Examples    | XDM\_CONST.DNS\_RECORD\_TYPE\_A, XDM\_CONST.DNS\_RECORD\_TYPE\_AAAA, XDM\_CONST.DNS\_RECORD\_TYPE\_AFSDB, XDM\_CONST.DNS\_RECORD\_TYPE\_APL, XDM\_CONST.DNS\_RECORD\_TYPE\_CAA |

#### `xdm.network.dns.dns_question.class`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The code specifying the class of the query. |
| Datatype    | Number                                      |
| Dataclass   | Scalar                                      |
