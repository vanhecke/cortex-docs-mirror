---
description: >-
  Map network events to Cortex XSIAM XDM fields for normalized network data and
  network stories.
tags:
  - cortex-xsiam
---

# XDM fields for mapping network events

Use this reference when you write Data Model Rules to map network traffic logs from custom or third-party sources to the Cortex Data Model (XDM). Cortex XSIAM creates network stories for XDM data only when every mandatory field on this page is mapped.

For each field, this page lists the corresponding **Network Story** field, the data type, and how to map it. Optional fields add context for investigations and detections, and are listed in [Optional XDM fields for network events](xdm-fields-for-mapping-network-events/optional-xdm-fields-for-network-events).

Once these network events are mapped, Cortex XSIAM provides out-of-the-box detection logic for third-party firewalls. For more information, see [Third-Party Firewalls](https://cortex-docs.paloaltonetworks.com/analytics-alerts/alerts-by-data-source/third-party-firewalls).

{% hint style="info" %}
**Note**

* For more information on the entire Cortex Data model (XDM) schema, see [Cortex XSIAM Data Model Schema](https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema).
* For technical conventions and implementation logic for complex network scenarios, see [Advanced network mapping: deep dives](xdm-fields-for-mapping-network-events/advanced-network-mapping-deep-dives).
{% endhint %}

## Mandatory fields

Map all of the following fields. If the log has no matching value, use the fallback listed in the table.

| XDM field                     | Network Story field         | Type           | Required value or fallback                   |
| ----------------------------- | --------------------------- | -------------- | -------------------------------------------- |
| `xdm.event.outcome`           | `action_outcome`            | enum           | `XDM_CONST.OUTCOME_UNKNOWN`                  |
| `xdm.event.tags`              | `dfe_labels`                | array          | Must include `XDM_CONST.EVENT_TAG_NETWORK`   |
| `xdm.event.type`              | `event_type`                | string         | Must contain `network`; fallback `"network"` |
| `xdm.network.ip_protocol`     | `action_network_protocol`   | integer (enum) | `XDM_CONST.IP_PROTOCOL_IP`                   |
| `xdm.network.protocol_layers` | `action_app_id_transitions` | array          | `arraycreate("IP")`                          |
| `xdm.source.host.device_id`   | `agent_id`                  | string         | `""`                                         |
| `xdm.source.ipv4`             | `action_local_ip`           | string         | `""` only if the source is IPv6-only         |
| `xdm.source.ipv6`             | `action_local_ip`           | string         | `""` if the source is IPv4-only              |
| `xdm.source.is_internal_ip`   | `is_internal_ip`            | boolean        | `false`                                      |
| `xdm.source.port`             | `action_local_port`         | integer        | `to_integer(0)`                              |
| `xdm.source.sent_bytes`       | `action_total_upload`       | integer        | `to_integer(0)`                              |
| `xdm.target.host.device_id`   | `dst_agent_id`              | string         | `""`                                         |
| `xdm.target.ipv4`             | `action_remote_ip`          | string         | `""` only if the target is IPv6-only         |
| `xdm.target.ipv6`             | `action_remote_ip`          | string         | `""` if the target is IPv4-only              |
| `xdm.target.is_internal_ip`   | `dst_is_internal_ip`        | boolean        | `false`                                      |
| `xdm.target.port`             | `action_remote_port`        | integer        | `to_integer(0)`                              |
| `xdm.target.sent_bytes`       | `action_total_download`     | integer        | `to_integer(0)`                              |

### xdm.event.outcome

* **Network Story Field**: `action_outcome`
* **Type**: enum
* **Description**: The final result of the network connection attempt.
* **Supported values**: Map vendor actions like allow/permit to `XDM_CONST.OUTCOME_SUCCESS` and deny/drop/block to `XDM_CONST.OUTCOME_FAILED`. Pad with `XDM_CONST.OUTCOME_UNKNOWN`.

### xdm.event.tags

* **Network Story Field**: `dfe_labels`
* **Type**: array
* **Description**: Tags applied to the event for story stitching.
* **Supported values**: Must include `XDM_CONST.EVENT_TAG_NETWORK`.

### xdm.event.type

* **Network Story Field**: `event_type`
* **Type**: string
* **Description**: The primary event classification.
* **Note**: Must resolve to a value that contains `network`. Pad with the literal `"network"`.

### xdm.network.ip\_protocol

* **Network Story Field**: `action_network_protocol`
* **Type**: integer (enum)
* **Description**: The transport protocol used for the connection.
* **Supported values**: Map using `XDM_CONST.IP_PROTOCOL_*` (e.g., `IP_PROTOCOL_TCP`). Use `IP_PROTOCOL_IP` as the neutral default if unknown.

### xdm.network.protocol\_layers

* **Network Story Field**: `action_app_id_transitions`
* **Type**: array
* **Description**: The stack of protocol layers identified in the traffic.
* **Implementation**: `arraycreate(...)` over known layers (e.g., "HTTP", "IP"). Pure pad `arraycreate("IP")`.

### xdm.source.host.device\_id

* **Network Story Field**: `agent_id`
* **Type**: string
* **Description**: Stable identifier for the client device.
* **Note**: Pad with an empty string `""` if unavailable.

### xdm.source.ipv4

* **Network Story Field**: `action_local_ip`
* **Type**: string
* **Description**: The observed IPv4 address of the client/source.
* **Note**: Pad with `""` only if the source is IPv6-only.

### xdm.source.ipv6

* **Network Story Field**: `action_local_ip`
* **Type**: string
* **Description**: The observed IPv6 address of the client/source.
* **Note**: Pad with `""` if the source is IPv4-only.

### xdm.source.is\_internal\_ip

* **Network Story Field**: `is_internal_ip`
* **Type**: boolean
* **Description**: Indicates if the source IP is internal to the network.
* **Implementation**: Derive using `incidr()` over RFC 1918 ranges. Pure pad `false`.

### xdm.source.port

* **Network Story Field**: `action_local_port`
* **Type**: integer
* **Description**: The source port of the client connection.
* **Implementation**: Map the real value; otherwise `to_integer(0)`.

### xdm.source.sent\_bytes

* **Network Story Field**: `action_total_upload`
* **Type**: integer
* **Description**: Total bytes sent by the source side.
* **Implementation**: Map the real value; otherwise `to_integer(0)`.

### xdm.target.host.device\_id

* **Network Story Field**: `dst_agent_id`
* **Type**: string
* **Description**: Stable identifier for the target device.
* **Note**: Pad with an empty string `""` if unavailable.

### xdm.target.ipv4

* **Network Story Field**: `action_remote_ip`
* **Type**: string
* **Description**: The observed IPv4 address of the target/destination.
* **Note**: Pad with `""` only if the target is IPv6-only.

### xdm.target.ipv6

* **Network Story Field**: `action_remote_ip`
* **Type**: string
* **Description**: The observed IPv6 address of the target/destination.
* **Note**: Pad with `""` if the target is IPv4-only.

### xdm.target.is\_internal\_ip

* **Network Story Field**: `dst_is_internal_ip`
* **Type**: boolean
* **Description**: Indicates if the target IP is internal to the network.
* **Implementation**: Derive using `incidr()` as for the source; pure pad `false`.

### xdm.target.port

* **Network Story Field**: `action_remote_port`
* **Type**: integer
* **Description**: The destination port of the connection.
* **Implementation**: Map the real value; otherwise `to_integer(0)`.

### xdm.target.sent\_bytes

* **Network Story Field**: `action_total_download`
* **Type**: integer
* **Description**: Total bytes sent by the target (received by the source).
* **Implementation**: Map the real value; otherwise `to_integer(0)`.

## Mandatory fields for HTTP events

Map these two fields together, and only if your network event carries an HTTP layer, such as Proxy or WAF logs.

### xdm.network.http.http\_header.header

* **Network Story Field**: The following header values are supported, which are then mapped to the `xdm.network.http.http_header.value` network story field (see below):
  * `Content-Length`
  * `User-Agent`
  * `Host`
  * `Content-Type`
  * `Referer`
* **Type**: string
* **Description**: The HTTP header name. Map when logs carry headers; otherwise `""`. The bare `xdm.network.http.http_header` is a container node, not a mappable field, so some data models reject it.

### xdm.network.http.http\_header.value

* **Network Story Field**: The following fields are supported based on the `xdm.network.http.http_header.header` network story field values as listed above:
  * **Content-Length**: `http_data.http_req_content_length`
  * **User-Agent**: `http_data.http_req_user_agent_header`
  * **Host**: `http_data.http_req_host_header`
  * **Content-Type**: `http_data.http_req_content_type_header`
  * **Referer**: `http_data.http_req_referer_header`
* **Type**: string
* **Description**: The HTTP header value. Map when logs carry headers; otherwise `""`. The bare `xdm.network.http.http_header` is a container node, not a mappable field, so some data models reject it.
