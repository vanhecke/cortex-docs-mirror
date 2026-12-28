---
tags:
  - cortex-xsiam
---

# xdm.source.user.access\_statistics

The user who initiated the activity.

|           |                           |
| --------- | ------------------------- |
| Datatype  | Compound.AccessStatistics |
| Dataclass | Compound                  |

## Fields

#### `xdm.source.user.access_statistics.services`

|             |                                                      |
| ----------- | ---------------------------------------------------- |
| Description | Total amount of services the identity has access to. |
| Datatype    | Number                                               |
| Dataclass   | Scalar                                               |

#### `xdm.source.user.access_statistics.resources`

|             |                                                       |
| ----------- | ----------------------------------------------------- |
| Description | Total amount of resources the identity has access to. |
| Datatype    | Number                                                |
| Dataclass   | Scalar                                                |

#### `xdm.source.user.access_statistics.sensitive_data`

|             |                                                                        |
| ----------- | ---------------------------------------------------------------------- |
| Description | Total amount of assets with sensitive data the identity has access to. |
| Datatype    | Number                                                                 |
| Dataclass   | Scalar                                                                 |
