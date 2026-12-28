---
tags:
  - cortex-xsiam
---

# xdm.target.application

The target application.

|           |                      |
| --------- | -------------------- |
| Datatype  | Compound.Application |
| Dataclass | Compound             |

## Fields

#### `xdm.target.application.name`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The name of the target application. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |

#### `xdm.target.application.version`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The version of the target application. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |

#### `xdm.target.application.publisher`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The publisher (vendor/company) of the target application. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |

#### `xdm.target.application.installation_timestamp`

|             |                                                  |
| ----------- | ------------------------------------------------ |
| Description | The installation time of the target application. |
| Datatype    | String                                           |
| Dataclass   | Scalar                                           |

#### `xdm.target.application.from_appstore`

|             |                                                                         |
| ----------- | ----------------------------------------------------------------------- |
| Description | Whether the target application was installed from an application store. |
| Datatype    | Boolean                                                                 |
| Dataclass   | Scalar                                                                  |

#### `xdm.target.application.bundle_id`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The Bundle ID of the target application. |
| Datatype    | String                                   |
| Dataclass   | Scalar                                   |
| Examples    | com.abc.def                              |
