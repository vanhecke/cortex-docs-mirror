---
tags:
  - cortex-xsiam
---

# xdm.network.http

Hypertext Transfer Protocol (HTTP) specific fields.

|           |               |
| --------- | ------------- |
| Datatype  | Compound.Http |
| Dataclass | Compound      |

## Field groups

* [`xdm.network.http.request`](http/request)
* [`xdm.network.http.response`](http/response)
* [`xdm.network.http.http_header`](http/http-header)

## Fields

#### `xdm.network.http.path`

|             |                |
| ----------- | -------------- |
| Description | The HTTP path. |
| Datatype    | String         |
| Dataclass   | Scalar         |

#### `xdm.network.http.browser`

|             |                                                     |
| ----------- | --------------------------------------------------- |
| Description | The browser from which the HTTP request originated. |
| Datatype    | String                                              |
| Dataclass   | Scalar                                              |

#### `xdm.network.http.domain`

|             |                                            |
| ----------- | ------------------------------------------ |
| Description | The domain this HTTP request is accessing. |
| Datatype    | String                                     |
| Dataclass   | Scalar                                     |

#### `xdm.network.http.tld`

|             |                                                           |
| ----------- | --------------------------------------------------------- |
| Description | The top level domain that this HTTP request is accessing. |
| Datatype    | String                                                    |
| Dataclass   | Scalar                                                    |

#### `xdm.network.http.url`

|             |                                       |
| ----------- | ------------------------------------- |
| Description | The URL address of this HTTP request. |
| Datatype    | String                                |
| Dataclass   | Scalar                                |

#### `xdm.network.http.url_category`

|             |                                                                                                                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The URL category. See https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000Cm5hCAC                                                                                           |
| Datatype    | [`XDM_CONST.URL_CATEGORY`](../../consts/url-category)                                                                                                                                             |
| Dataclass   | Scalar                                                                                                                                                                                            |
| Examples    | XDM\_CONST.URL\_CATEGORY\_ABORTION, XDM\_CONST.URL\_CATEGORY\_ABUSED\_DRUGS, XDM\_CONST.URL\_CATEGORY\_ADULT, XDM\_CONST.URL\_CATEGORY\_ALCOHOL\_AND\_TOBACCO, XDM\_CONST.URL\_CATEGORY\_AUCTIONS |

#### `xdm.network.http.referrer`

|             |                                    |
| ----------- | ---------------------------------- |
| Description | The HTTP request referrer address. |
| Datatype    | String                             |
| Dataclass   | Scalar                             |

#### `xdm.network.http.method`

|             |                                                                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The HTTP method that this request is using.                                                                                                                                  |
| Datatype    | [`XDM_CONST.HTTP_METHOD`](../../consts/http-method)                                                                                                                          |
| Dataclass   | Scalar                                                                                                                                                                       |
| Examples    | XDM\_CONST.HTTP\_METHOD\_ACL, XDM\_CONST.HTTP\_METHOD\_BASELINE\_CONTROL, XDM\_CONST.HTTP\_METHOD\_BIND, XDM\_CONST.HTTP\_METHOD\_CHECKIN, XDM\_CONST.HTTP\_METHOD\_CHECKOUT |

#### `xdm.network.http.content_type`

|             |                                        |
| ----------- | -------------------------------------- |
| Description | The content type of this HTTP request. |
| Datatype    | String                                 |
| Dataclass   | Scalar                                 |
| Examples    | application/json                       |

#### `xdm.network.http.response_code`

|             |                                                                                                                                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Description | The HTTP request response code.                                                                                                                                                                          |
| Datatype    | [`XDM_CONST.HTTP_RSP_CODE`](../../consts/http-rsp-code)                                                                                                                                                  |
| Dataclass   | Scalar                                                                                                                                                                                                   |
| Examples    | XDM\_CONST.HTTP\_RSP\_CODE\_CONTINUE, XDM\_CONST.HTTP\_RSP\_CODE\_SWITCHING\_PROTOCOLS, XDM\_CONST.HTTP\_RSP\_CODE\_PROCESSING, XDM\_CONST.HTTP\_RSP\_CODE\_EARLY\_HINTS, XDM\_CONST.HTTP\_RSP\_CODE\_OK |

#### `xdm.network.http.version`

|             |                          |
| ----------- | ------------------------ |
| Description | The HTTP version in use. |
| Datatype    | Float                    |
| Dataclass   | Scalar                   |
| Examples    | 1.1, 2.0                 |
