# xdm.network.dcerpc

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.dcerpc
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/dcerpc
Products: cortex-xsiam
DCE/RPC (Distributed Computing Environment/Remote Procedure Calls) specific fields

|  |  |
| --- | --- |
| Datatype | Compound.Dcerpc |
| Dataclass | Compound |

## Fields

#### `xdm.network.dcerpc.operation`

|  |  |
| --- | --- |
| Description | The RPC operation used. A combination of UUID and OpNum. |
| Datatype | [`XDM_CONST.DCERPC_OPERATION`](../../consts/dcerpc-operation.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.DCERPC_OPERATION_NETR_JOB_ADD, XDM_CONST.DCERPC_OPERATION_SERVER_ALIVE, XDM_CONST.DCERPC_OPERATION_GET_OBJECT |

#### `xdm.network.dcerpc.interface_uuid`

|  |  |
| --- | --- |
| Description | The UUID of the RPC interface used. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.network.dcerpc.opnum`

|  |  |
| --- | --- |
| Description | The RPC operation number used. |
| Datatype | Number |
| Dataclass | Scalar |

#### `xdm.network.dcerpc.svcctl_buffer`

|  |  |
| --- | --- |
| Description | The buffer sent via SMB svcctl MSRPC Interface. |
| Datatype | String |
| Dataclass | Scalar |
