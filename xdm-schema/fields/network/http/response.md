---
tags:
  - cortex-xsiam
---

# xdm.network.http.response

An HTTP response data.

|           |                   |
| --------- | ----------------- |
| Datatype  | Compound.Response |
| Dataclass | Compound          |

## Field groups

* [`xdm.network.http.response.headers`](response/headers)

## Fields

#### `xdm.network.http.response.content_type`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The content type of this HTTP response |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |
| Examples    | application/json                       |

#### `xdm.network.http.response.method`

|             |                                                                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The HTTP method that this request is using.                                                                                                                                  |
| Datatype    | [`XDM_CONST.HTTP_METHOD`](../../../consts/http-method)                                                                                                                       |
| Dataclass   | Scalar                                                                                                                                                                       |
| Examples    | XDM\_CONST.HTTP\_METHOD\_ACL, XDM\_CONST.HTTP\_METHOD\_BASELINE\_CONTROL, XDM\_CONST.HTTP\_METHOD\_BIND, XDM\_CONST.HTTP\_METHOD\_CHECKIN, XDM\_CONST.HTTP\_METHOD\_CHECKOUT |

#### `xdm.network.http.response.status_code`

|             |                                                                                                                                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | Response status code.                                                                                                                                                                                    |
| Datatype    | [`XDM_CONST.HTTP_RSP_CODE`](../../../consts/http-rsp-code)                                                                                                                                               |
| Dataclass   | Scalar                                                                                                                                                                                                   |
| Examples    | XDM\_CONST.HTTP\_RSP\_CODE\_CONTINUE, XDM\_CONST.HTTP\_RSP\_CODE\_SWITCHING\_PROTOCOLS, XDM\_CONST.HTTP\_RSP\_CODE\_PROCESSING, XDM\_CONST.HTTP\_RSP\_CODE\_EARLY\_HINTS, XDM\_CONST.HTTP\_RSP\_CODE\_OK |
