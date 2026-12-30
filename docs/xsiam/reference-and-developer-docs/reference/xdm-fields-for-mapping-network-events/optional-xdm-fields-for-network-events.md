# Optional XDM fields for network events

Path: Cortex XSIAM Documentation > Reference and developer docs > Reference > XDM fields for mapping network events > Optional XDM fields for network events
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/reference/xdm-fields-for-mapping-network-events/optional-xdm-fields-for-network-events
Products: cortex-xsiam
Summary: Optional Cortex XSIAM XDM fields that add context to network stories for investigations and detections.
These fields aren't needed to create network stories, but they add context that analysts and detections use, such as the URL, DNS query, or file involved in the connection. Map the ones your logs support, after you map the fields in [XDM fields for mapping network events]().

## xdm.network.http.url_category

* **Network Story Field**: `dst_action_url_category`
* **Type**: enum
* **Description**: The vendor-assigned URL category.
* **Implementation**: Map to the closest `XDM_CONST.URL_CATEGORY_*` member; pad `URL_CATEGORY_UNKNOWN`.

## xdm.network.dns.dns_question.name

* **Network Story Field**: `dns_query_name`
* **Type**: string
* **Description**: The queried domain name for DNS traffic.

## xdm.network.http.url

* **Network Story Field**: `http_data.http_req_uri_path`
* **Type**: string
* **Description**: The full requested URL.

## xdm.network.tls

* **Network Story Field**: `ssl_data`
* **Type**: string
* **Description**: TLS summary string.

## xdm.source.user.username

* **Network Story Field**: `actor_primary_username`
* **Type**: string
* **Description**: Human-readable display name for the source user.

## xdm.target.file.filename

* **Network Story Field**: `file_data.file_name`
* **Type**: string
* **Description**: Name of the file being transferred.

## xdm.target.host.hostname

* **Network Story Field**: `dst_agent_hostname`
* **Type**: string
* **Description**: Hostname of the target device.
