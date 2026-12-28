---
tags:
  - cortex-xsiam
---

# xdm.source.identity.access\_statistics

The identity who initiated the activity.

|           |                           |
| --------- | ------------------------- |
| Datatype  | Compound.AccessStatistics |
| Dataclass | Compound                  |

## Fields

#### `xdm.source.identity.access_statistics.services`

|             |                                                      |
| ----------- | ---------------------------------------------------- |
| Description | Total amount of services the identity has access to. |
| Datatype    | Number                                               |
| Dataclass   | Scalar                                               |

#### `xdm.source.identity.access_statistics.resources`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | Total amount of resources the identity has access to. |
| Datatype    | Number                                                |
| Dataclass   | Scalar                                                |

#### `xdm.source.identity.access_statistics.sensitive_data`

|             |                                                                        |
| ----------- | ---------------------------------------------------------------------- |
| Description | Total amount of assets with sensitive data the identity has access to. |
| Datatype    | Number                                                                 |
| Dataclass   | Scalar                                                                 |
