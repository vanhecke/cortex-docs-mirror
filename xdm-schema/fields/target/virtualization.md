---
tags:
  - cortex-xsiam
---

# xdm.target.virtualization

Virtualization fields.

|           |                         |
| --------- | ----------------------- |
| Datatype  | Compound.Virtualization |
| Dataclass | Compound                |

## Field groups

* [`xdm.target.virtualization.data_center`](virtualization/data-center)
* [`xdm.target.virtualization.data_store`](virtualization/data-store)
* [`xdm.target.virtualization.task`](virtualization/task)
* [`xdm.target.virtualization.vm`](virtualization/vm)

## Fields

#### `xdm.target.virtualization.script_name`

|             |                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Description | The name of the script or automation component that executed the command referenced in the event. |
| Datatype    | String                                                                                            |
| Dataclass   | Scalar                                                                                            |
