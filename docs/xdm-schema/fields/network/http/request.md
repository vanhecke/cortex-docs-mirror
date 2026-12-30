# xdm.network.http.request

Path: XSIAM Data Model Schema > XDM Fields > xdm.network > xdm.network.http > xdm.network.http.request
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/fields/network/http/request
Products: cortex-xsiam
An HTTP request data

|  |  |
| --- | --- |
| Datatype | Compound.Request |
| Dataclass | Compound |

## Field groups

* [`xdm.network.http.request.headers`](request/headers.md)
* [`xdm.network.http.request.query_params`](request/query-params.md)

## Fields

#### `xdm.network.http.request.content_type`

|  |  |
| --- | --- |
| Description | The content type of this HTTP request. |
| Datatype | String |
| Dataclass | Scalar |
| Examples | application/json |

#### `xdm.network.http.request.method`

|  |  |
| --- | --- |
| Description | The HTTP method that this request is using. |
| Datatype | [`XDM_CONST.HTTP_METHOD`](../../../consts/http-method.md) |
| Dataclass | Scalar |
| Examples | XDM_CONST.HTTP_METHOD_ACL, XDM_CONST.HTTP_METHOD_BASELINE_CONTROL, XDM_CONST.HTTP_METHOD_BIND, XDM_CONST.HTTP_METHOD_CHECKIN, XDM_CONST.HTTP_METHOD_CHECKOUT |

#### `xdm.network.http.request.user_agent`

|  |  |
| --- | --- |
| Description | The user agent from which this request originated. |
| Datatype | String |
| Dataclass | Scalar |

#### `xdm.network.http.request.client_type`

|  |  |
| --- | --- |
| Description | The HTTP client type. |
| Datatype | String |
| Dataclass | Scalar |
