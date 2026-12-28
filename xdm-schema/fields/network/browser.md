---
tags:
  - cortex-xsiam
---

# xdm.network.browser

Browser telemetry fields (e.g. Prisma Access Browser).

|           |                  |
| --------- | ---------------- |
| Datatype  | Compound.Browser |
| Dataclass | Compound         |

## Field groups

* [`xdm.network.browser.tab`](browser/tab)
* [`xdm.network.browser.frame`](browser/frame)
* [`xdm.network.browser.policy`](browser/policy)

## Fields

#### `xdm.network.browser.brand`

|             |                               |
| ----------- | ----------------------------- |
| Description | The brand of the browser.     |
| Datatype    | String                        |
| Dataclass   | Scalar                        |
| Examples    | Chrome, Prisma Access Browser |

#### `xdm.network.browser.identifier`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | A unique identifier of the browser device. |
| Datatype    | String                                     |
| Dataclass   | Scalar                                     |
| Examples    | 4d91a186-bb85-4bbb-aa3a-8bff0ff29a83       |

#### `xdm.network.browser.device_groups_names`

|             |                                                               |
| ----------- | ------------------------------------------------------------- |
| Description | The names of the device groups the browser device belongs to. |
| Datatype    | String                                                        |
| Dataclass   | Array                                                         |
