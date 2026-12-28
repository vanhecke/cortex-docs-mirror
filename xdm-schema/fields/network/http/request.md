---
tags:
  - cortex-xsiam
---

# xdm.network.http.request

An HTTP request data

|           |                  |
| --------- | ---------------- |
| Datatype  | Compound.Request |
| Dataclass | Compound         |

## Field groups

* [`xdm.network.http.request.headers`](request/headers)
* [`xdm.network.http.request.query_params`](request/query-params)

## Fields

#### `xdm.network.http.request.content_type`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The content type of this HTTP request. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |
| Examples    | application/json                       |

#### `xdm.network.http.request.method`

|             |                                                                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The HTTP method that this request is using.                                                                                                                                  |
| Datatype    | [`XDM_CONST.HTTP_METHOD`](../../../consts/http-method)                                                                                                                       |
| Dataclass   | Scalar                                                                                                                                                                       |
| Examples    | XDM\_CONST.HTTP\_METHOD\_ACL, XDM\_CONST.HTTP\_METHOD\_BASELINE\_CONTROL, XDM\_CONST.HTTP\_METHOD\_BIND, XDM\_CONST.HTTP\_METHOD\_CHECKIN, XDM\_CONST.HTTP\_METHOD\_CHECKOUT |

#### `xdm.network.http.request.user_agent`

|             |                                                    |
| ----------- | -------------------------------------------------- |
| Description | The user agent from which this request originated. |
| Datatype    | String                                             |
| Dataclass   | Scalar                                             |

#### `xdm.network.http.request.client_type`

|             |                       |
| ----------- | --------------------- |
| Description | The HTTP client type. |
| Datatype    | String                |
| Dataclass   | Scalar                |
