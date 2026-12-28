---
tags:
  - cortex-xsiam
---

# xdm.event

An event that occurred

## Fields

#### `xdm.event.id`

|             |                                          |
| ----------- | ---------------------------------------- |
| Description | The event ID within the original source. |
| Datatype    | String                                   |
| Dataclass   | Scalar                                   |

#### `xdm.event.type`

|             |                               |
| ----------- | ----------------------------- |
| Description | The event type.               |
| Datatype    | String                        |
| Dataclass   | Scalar                        |
| Examples    | NETWORK, PROCESS, AUDIT, HOST |

#### `xdm.event.original_event_type`

|             |                          |
| ----------- | ------------------------ |
| Description | The original event type. |
| Datatype    | String                   |
| Dataclass   | Scalar                   |

#### `xdm.event.operation`

|             |                                                                                                                                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The operation type.                                                                                                                                                                                                    |
| Datatype    | [`XDM_CONST.OPERATION_TYPE`](../consts/operation-type)                                                                                                                                                                 |
| Dataclass   | Scalar                                                                                                                                                                                                                 |
| Examples    | XDM\_CONST.OPERATION\_TYPE\_DIR\_CREATE, XDM\_CONST.OPERATION\_TYPE\_FILE\_WRITE, XDM\_CONST.OPERATION\_TYPE\_IMAGE\_LOAD, XDM\_CONST.OPERATION\_TYPE\_PROCESS\_TERMINATE, XDM\_CONST.OPERATION\_TYPE\_PROCESS\_CREATE |

#### `xdm.event.operation_sub_type`

|             |                         |
| ----------- | ----------------------- |
| Description | The operation sub-type. |
| Datatype    | String                  |
| Dataclass   | Scalar                  |
| Examples    | INJECTION, TUNNEL, NTLM |

#### `xdm.event.description`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The event's message or description. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |

#### `xdm.event.tags`

|             |                                                                                                                                                                 |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | List of tags that are related to the activity.                                                                                                                  |
| Datatype    | [`XDM_CONST.EVENT_TAG`](../consts/event-tag)                                                                                                                    |
| Dataclass   | Array                                                                                                                                                           |
| Examples    | XDM\_CONST.EVENT\_TAG\_AUTHENTICATION, XDM\_CONST.EVENT\_TAG\_NETWORK, XDM\_CONST.EVENT\_TAG\_CLOUD, XDM\_CONST.EVENT\_TAG\_SAAS, XDM\_CONST.EVENT\_TAG\_ONPREM |

#### `xdm.event.outcome`

|             |                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------- |
| Description | The result of this activity.                                                                                      |
| Datatype    | [`XDM_CONST.OUTCOME`](../consts/outcome)                                                                          |
| Dataclass   | Scalar                                                                                                            |
| Examples    | XDM\_CONST.OUTCOME\_SUCCESS, XDM\_CONST.OUTCOME\_FAILED, XDM\_CONST.OUTCOME\_PARTIAL, XDM\_CONST.OUTCOME\_UNKNOWN |

#### `xdm.event.outcome_reason`

|             |                             |
| ----------- | --------------------------- |
| Description | The reason for the outcome. |
| Datatype    | String                      |
| Dataclass   | Scalar                      |

#### `xdm.event.duration`

|             |                                                                        |
| ----------- | ---------------------------------------------------------------------- |
| Description | The amount of time, in milliseconds, for the completion of the action. |
| Datatype    | Number                                                                 |
| Dataclass   | Scalar                                                                 |
| Unit        | Milliseconds                                                           |

#### `xdm.event.is_completed`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | Whether the action was completed or is ongoing. |
| Datatype    | Boolean                                         |
| Dataclass   | Scalar                                          |

#### `xdm.event.log_level`

|             |                                                                                                                             |
| ----------- | --------------------------------------------------------------------------------------------------------------------------- |
| Description | The importance level of the event.                                                                                          |
| Datatype    | [`XDM_CONST.LOG_LEVEL`](../consts/log-level)                                                                                |
| Dataclass   | Scalar                                                                                                                      |
| Examples    | XDM\_CONST.LOG\_LEVEL\_CRITICAL, XDM\_CONST.LOG\_LEVEL\_ERROR, XDM\_CONST.LOG\_LEVEL\_WARNING, XDM\_CONST.LOG\_LEVEL\_DEBUG |

#### `xdm.event.format`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | The log format in which the data was sent. |
| Datatype    | String                                     |
| Dataclass   | Scalar                                     |
| Examples    | RFC-5424, RFC-3164, CEF                    |
