---
tags:
  - cortex-xsiam
---

# xdm.source.agent

The agent on the host that initiated the activity.

|           |                |
| --------- | -------------- |
| Datatype  | Compound.Agent |
| Dataclass | Compound       |

## Fields

#### `xdm.source.agent.identifier`

|             |                                                              |
| ----------- | ------------------------------------------------------------ |
| Description | The ID of the agent on the host that initiated the activity. |
| Datatype    | String                                                       |
| Dataclass   | Scalar                                                       |

#### `xdm.source.agent.type`

|             |                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Description | The type of the agent on the host that initiated the activity                                                                  |
| Datatype    | [`XDM_CONST.AGENT_TYPE`](../../consts/agent-type)                                                                              |
| Dataclass   | Scalar                                                                                                                         |
| Examples    | XDM\_CONST.AGENT\_TYPE\_REGULAR, XDM\_CONST.AGENT\_TYPE\_COLLECTOR, XDM\_CONST.AGENT\_TYPE\_VDI, XDM\_CONST.AGENT\_TYPE\_CLOUD |

#### `xdm.source.agent.flavor`

|             |                                                                                                                |
| ----------- | -------------------------------------------------------------------------------------------------------------- |
| Description | The agent operation type.                                                                                      |
| Datatype    | [`XDM_CONST.AGENT_FLAVOR`](../../consts/agent-flavor)                                                          |
| Dataclass   | Scalar                                                                                                         |
| Examples    | XDM\_CONST.AGENT\_FLAVOR\_STANDARD, XDM\_CONST.AGENT\_FLAVOR\_NANO, XDM\_CONST.AGENT\_FLAVOR\_CLOUD\_OPTIMIZED |

#### `xdm.source.agent.version`

|             |                                                                   |
| ----------- | ----------------------------------------------------------------- |
| Description | The version of the agent on the host that initiated the activity. |
| Datatype    | String                                                            |
| Dataclass   | Scalar                                                            |

#### `xdm.source.agent.content_version`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | The content version of the agent on the host that initiated the activity. |
| Datatype    | String                                                                    |
| Dataclass   | Scalar                                                                    |

#### `xdm.source.agent.installation_time`

|             |                                                                             |
| ----------- | --------------------------------------------------------------------------- |
| Description | The installation time of the agent on the host that initiated the activity. |
| Datatype    | Timestamp                                                                   |
| Dataclass   | Scalar                                                                      |

#### `xdm.source.agent.last_communicated_time`

|             |                                                                               |
| ----------- | ----------------------------------------------------------------------------- |
| Description | The last time the agent on the host that initiated the activity communicated. |
| Datatype    | UnixMillis                                                                    |
| Dataclass   | Scalar                                                                        |
| Examples    | 1716549375886                                                                 |

#### `xdm.source.agent.installation_id`

|             |                                                                           |
| ----------- | ------------------------------------------------------------------------- |
| Description | the installation ID of the agent on the host that initiated the activity. |
| Datatype    | String                                                                    |
| Dataclass   | Scalar                                                                    |
| Examples    | b6ebc06b3bf348d2bd529a9bf463257e                                          |

#### `xdm.source.agent.operational_status`

|             |                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The operational status of the agent on the host that initiated the activity.                                                                                      |
| Datatype    | [`XDM_CONST.AGENT_OPERATIONAL_STATUS`](../../consts/agent-operational-status)                                                                                     |
| Dataclass   | Scalar                                                                                                                                                            |
| Examples    | XDM\_CONST.AGENT\_OPERATIONAL\_STATUS\_PROTECTED, XDM\_CONST.AGENT\_OPERATIONAL\_STATUS\_UNPROTECTED, XDM\_CONST.AGENT\_OPERATIONAL\_STATUS\_PARTIALLY\_PROTECTED |

#### `xdm.source.agent.operational_status_details`

|             |                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| Description | Additional details about the operational status of the agent on the host that initiated the activity. |
| Datatype    | String                                                                                                |
| Dataclass   | Array                                                                                                 |
| Examples    | Linux kernel version is not supported                                                                 |
