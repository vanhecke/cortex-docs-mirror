---
tags:
  - cortex-xsiam
---

# xdm.network.dns.dns\_resource\_record

A resource record, commonly referred to as an RR,is the unit of information entry in DNS zone files; RRs are the basic building blocks ofhost name and IP information and are used to resolve all DNS queries. Resource records comein a fairly wide variety of types in order to provide extended name-resolution services.

|           |                            |
| --------- | -------------------------- |
| Datatype  | Compound.DnsResourceRecord |
| Dataclass | Compound                   |

## Fields

#### `xdm.network.dns.dns_resource_record.name`

|             |                  |
| ----------- | ---------------- |
| Description | The domain name. |
| Datatype    | String           |
| Dataclass   | Scalar           |

#### `xdm.network.dns.dns_resource_record.type`

|             |                                                                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The code specifying the type of query.                                                                                                                                         |
| Datatype    | [`XDM_CONST.DNS_RECORD_TYPE`](../../../consts/dns-record-type)                                                                                                                 |
| Dataclass   | Scalar                                                                                                                                                                         |
| Examples    | XDM\_CONST.DNS\_RECORD\_TYPE\_A, XDM\_CONST.DNS\_RECORD\_TYPE\_AAAA, XDM\_CONST.DNS\_RECORD\_TYPE\_AFSDB, XDM\_CONST.DNS\_RECORD\_TYPE\_APL, XDM\_CONST.DNS\_RECORD\_TYPE\_CAA |

#### `xdm.network.dns.dns_resource_record.class`

|             |                                             |
| ----------- | ------------------------------------------- |
| Description | The code specifying the class of the query. |
| Datatype    | Number                                      |
| Dataclass   | Scalar                                      |

#### `xdm.network.dns.dns_resource_record.value`

|             |                                              |
| ----------- | -------------------------------------------- |
| Description | The payload or response to the DNS question. |
| Datatype    | String                                       |
| Dataclass   | Scalar                                       |
