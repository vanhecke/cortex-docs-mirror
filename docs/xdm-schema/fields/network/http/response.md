# xdm.network.http.response

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.http > xdm.network.http.response
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/http/response
Products: cortex-xsiam
An HTTP response data.

|  |  |
| --- | --- |
| Datatype | Compound.Response |
| Dataclass | Compound |

## Field groups

* [`xdm.network.http.response.headers`](response/headers.md)

## Fields

#### `xdm.network.http.response.content_type`

|  |  |
| --- | --- |
| Description | The content type of this HTTP response |
| Datatype | String |
| Dataclass | Scalar |
| Examples | application/json |

#### `xdm.network.http.response.method`

|  |  |
| --- | --- |
| Description | The HTTP method that this request is using. |
| Datatype | [`XDM_CONST.HTTP_METHOD`](../../../consts/http-method.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.HTTP_METHOD_ACL, XDM_CONST.HTTP_METHOD_BASELINE_CONTROL, XDM_CONST.HTTP_METHOD_BIND, XDM_CONST.HTTP_METHOD_CHECKIN, XDM_CONST.HTTP_METHOD_CHECKOUT |

#### `xdm.network.http.response.status_code`

|  |  |
| --- | --- |
| Description | Response status code. |
| Datatype | [`XDM_CONST.HTTP_RSP_CODE`](../../../consts/http-rsp-code.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.HTTP_RSP_CODE_CONTINUE, XDM_CONST.HTTP_RSP_CODE_SWITCHING_PROTOCOLS, XDM_CONST.HTTP_RSP_CODE_PROCESSING, XDM_CONST.HTTP_RSP_CODE_EARLY_HINTS, XDM_CONST.HTTP_RSP_CODE_OK |
