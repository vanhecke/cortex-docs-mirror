---
tags:
  - cortex-xsiam
---

# xdm.network.dcerpc

DCE/RPC (Distributed Computing Environment/Remote Procedure Calls) specific fields

|           |                 |
| --------- | --------------- |
| Datatype  | Compound.Dcerpc |
| Dataclass | Compound        |

## Fields

#### `xdm.network.dcerpc.operation`

|             |                                                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Description | The RPC operation used. A combination of UUID and OpNum.                                                                             |
| Datatype    | [`XDM_CONST.DCERPC_OPERATION`](../../consts/dcerpc-operation)                                                                        |
| Dataclass   | Scalar                                                                                                                               |
| Examples    | XDM\_CONST.DCERPC\_OPERATION\_NETR\_JOB\_ADD, XDM\_CONST.DCERPC\_OPERATION\_SERVER\_ALIVE, XDM\_CONST.DCERPC\_OPERATION\_GET\_OBJECT |

#### `xdm.network.dcerpc.interface_uuid`

|             |                                     |
| ----------- | ----------------------------------- |
| Description | The UUID of the RPC interface used. |
| Datatype    | String                              |
| Dataclass   | Scalar                              |

#### `xdm.network.dcerpc.opnum`

|             |                                |
| ----------- | ------------------------------ |
| Description | The RPC operation number used. |
| Datatype    | Number                         |
| Dataclass   | Scalar                         |

#### `xdm.network.dcerpc.svcctl_buffer`

|             |                                                 |
| ----------- | ----------------------------------------------- |
| Description | The buffer sent via SMB svcctl MSRPC Interface. |
| Datatype    | String                                          |
| Dataclass   | Scalar                                          |
