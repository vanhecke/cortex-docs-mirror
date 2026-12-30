# xdm.source.agent

Path: XSIAM Data Model Schema > XDM Fields > xdm.source > xdm.source.agent
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/source/agent
Products: cortex-xsiam
The agent on the host that initiated the activity.

|  |  |
| --- | --- |
| Datatype | Compound.Agent |
| Dataclass | Compound |

## Fields

#### `xdm.source.agent.identifier`

|  |  |
| --- | --- |
| Description | The ID of the agent on the host that initiated the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.source.agent.type`

|  |  |
| --- | --- |
| Description | The type of the agent on the host that initiated the activity |
| Datatype | [`XDM_CONST.AGENT_TYPE`](../../consts/agent-type.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_TYPE_REGULAR, XDM_CONST.AGENT_TYPE_COLLECTOR, XDM_CONST.AGENT_TYPE_VDI, XDM_CONST.AGENT_TYPE_CLOUD |

#### `xdm.source.agent.flavor`

|  |  |
| --- | --- |
| Description | The agent operation type. |
| Datatype | [`XDM_CONST.AGENT_FLAVOR`](../../consts/agent-flavor.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_FLAVOR_STANDARD, XDM_CONST.AGENT_FLAVOR_NANO, XDM_CONST.AGENT_FLAVOR_CLOUD_OPTIMIZED |

#### `xdm.source.agent.version`

|  |  |
| --- | --- |
| Description | The version of the agent on the host that initiated the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.source.agent.content_version`

|  |  |
| --- | --- |
| Description | The content version of the agent on the host that initiated the activity. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.source.agent.installation_time`

|  |  |
| --- | --- |
| Description | The installation time of the agent on the host that initiated the activity. |
| Datatype | Timestamp |
| Dataclass | Scalar |

#### `xdm.source.agent.last_communicated_time`

|  |  |
| --- | --- |
| Description | The last time the agent on the host that initiated the activity communicated. |
| Datatype | UnixMillis |
| Dataclass | Scalar |
| Examples | 1716549375886 |

#### `xdm.source.agent.installation_id`

|  |  |
| --- | --- |
| Description | the installation ID of the agent on the host that initiated the activity. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | b6ebc06b3bf348d2bd529a9bf463257e |

#### `xdm.source.agent.operational_status`

|  |  |
| --- | --- |
| Description | The operational status of the agent on the host that initiated the activity. |
| Datatype | [`XDM_CONST.AGENT_OPERATIONAL_STATUS`](../../consts/agent-operational-status.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_OPERATIONAL_STATUS_PROTECTED, XDM_CONST.AGENT_OPERATIONAL_STATUS_UNPROTECTED, XDM_CONST.AGENT_OPERATIONAL_STATUS_PARTIALLY_PROTECTED |

#### `xdm.source.agent.operational_status_details`

|  |  |
| --- | --- |
| Description | Additional details about the operational status of the agent on the host that initiated the activity. |
| Datatype | String |
| Dataclass | Array |
| Examples | Linux kernel version is not supported |
