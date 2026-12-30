# xdm.target.agent

Path: XSIAM Data Model Schema > XDM Fields > xdm.target > xdm.target.agent
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/target/agent
Products: cortex-xsiam
The agent on the target host.

|  |  |
| --- | --- |
| Datatype | Compound.Agent |
| Dataclass | Compound |

## Fields

#### `xdm.target.agent.identifier`

|  |  |
| --- | --- |
| Description | The ID of the agent on the target host. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.agent.type`

|  |  |
| --- | --- |
| Description | The type of the agent on the target host |
| Datatype | [`XDM_CONST.AGENT_TYPE`](../../consts/agent-type.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_TYPE_REGULAR, XDM_CONST.AGENT_TYPE_COLLECTOR, XDM_CONST.AGENT_TYPE_VDI, XDM_CONST.AGENT_TYPE_CLOUD |

#### `xdm.target.agent.flavor`

|  |  |
| --- | --- |
| Description | The agent operation type. |
| Datatype | [`XDM_CONST.AGENT_FLAVOR`](../../consts/agent-flavor.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_FLAVOR_STANDARD, XDM_CONST.AGENT_FLAVOR_NANO, XDM_CONST.AGENT_FLAVOR_CLOUD_OPTIMIZED |

#### `xdm.target.agent.version`

|  |  |
| --- | --- |
| Description | The version of the agent on the target host. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.agent.content_version`

|  |  |
| --- | --- |
| Description | The content version of the agent on the target host. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.target.agent.installation_time`

|  |  |
| --- | --- |
| Description | The installation time of the agent on the target host. |
| Datatype | Timestamp |
| Dataclass | Scalar |

#### `xdm.target.agent.last_communicated_time`

|  |  |
| --- | --- |
| Description | The last time the agent on the target host communicated. |
| Datatype | UnixMillis |
| Dataclass | Scalar |
| Examples | 1716549375886 |

#### `xdm.target.agent.installation_id`

|  |  |
| --- | --- |
| Description | the installation ID of the agent on the target host. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | b6ebc06b3bf348d2bd529a9bf463257e |

#### `xdm.target.agent.operational_status`

|  |  |
| --- | --- |
| Description | The operational status of the agent on the target host. |
| Datatype | [`XDM_CONST.AGENT_OPERATIONAL_STATUS`](../../consts/agent-operational-status.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.AGENT_OPERATIONAL_STATUS_PROTECTED, XDM_CONST.AGENT_OPERATIONAL_STATUS_UNPROTECTED, XDM_CONST.AGENT_OPERATIONAL_STATUS_PARTIALLY_PROTECTED |

#### `xdm.target.agent.operational_status_details`

|  |  |
| --- | --- |
| Description | Additional details about the operational status of the agent on the target host. |
| Datatype | String |
| Dataclass | Array |
| Examples | Linux kernel version is not supported |
