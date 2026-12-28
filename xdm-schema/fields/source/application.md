---
tags:
  - cortex-xsiam
---

# xdm.source.application

The source application that initiated the activity

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.Application |
| Dataclass | Compound             |

## Fields

#### `xdm.source.application.name`

|             |                                                                 |
| ----------- | --------------------------------------------------------------- |
| Description | The name of the source application that initiated the activity. |
| Datatype    | String                                                          |
| Dataclass   | Scalar                                                          |

#### `xdm.source.application.version`

|             |                                                                    |
| ----------- | ------------------------------------------------------------------ |
| Description | The version of the source application that initiated the activity. |
| Datatype    | String                                                             |
| Dataclass   | Scalar                                                             |

#### `xdm.source.application.publisher`

|             |                                                                                       |
| ----------- | ------------------------------------------------------------------------------------- |
| Description | The publisher (vendor/company) of the source application that initiated the activity. |
| Datatype    | String                                                                                |
| Dataclass   | Scalar                                                                                |

#### `xdm.source.application.installation_timestamp`

|             |                                                                              |
| ----------- | ---------------------------------------------------------------------------- |
| Description | The installation time of the source application that initiated the activity. |
| Datatype    | String                                                                       |
| Dataclass   | Scalar                                                                       |

#### `xdm.source.application.from_appstore`

|             |                                                                                                     |
| ----------- | --------------------------------------------------------------------------------------------------- |
| Description | Whether the source application that initiated the activity was installed from an application store. |
| Datatype    | Boolean                                                                                             |
| Dataclass   | Scalar                                                                                              |

#### `xdm.source.application.bundle_id`

|             |                                                                      |
| ----------- | -------------------------------------------------------------------- |
| Description | The Bundle ID of the source application that initiated the activity. |
| Datatype    | String                                                               |
| Dataclass   | Scalar                                                               |
| Examples    | com.abc.def                                                          |
