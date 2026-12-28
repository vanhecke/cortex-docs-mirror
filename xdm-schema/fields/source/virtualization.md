---
tags:
  - cortex-xsiam
---

# xdm.source.virtualization

Virtualization fields.

|           |                         |
| --------- | ----------------------- |
| Datatype  | Compound.Virtualization |
| Dataclass | Compound                |

## Field groups

* [`xdm.source.virtualization.data_center`](virtualization/data-center)
* [`xdm.source.virtualization.data_store`](virtualization/data-store)
* [`xdm.source.virtualization.task`](virtualization/task)
* [`xdm.source.virtualization.vm`](virtualization/vm)

## Fields

#### `xdm.source.virtualization.script_name`

|             |                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Description | The name of the script or automation component that executed the command referenced in the event. |
| Datatype    | String                                                                                            |
| Dataclass   | Scalar                                                                                            |
