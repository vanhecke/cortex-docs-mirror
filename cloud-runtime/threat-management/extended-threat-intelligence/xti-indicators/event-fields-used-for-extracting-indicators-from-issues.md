---
description: Reference the event fields used to extract indicators from issues.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Event fields used for extracting indicators from issues

Indicators are extracted from an issue based on either the artifacts or events of the issue. Specifically, they are extracted when:

* The indicator type is a _Domain_, _IP_, _Hash_, or _URL_; _or_
* At least one of the following event fields has a value:

<table data-header-hidden><thead><tr><th width="327.41796875"></th><th width="251.32421875"></th><th></th></tr></thead><tbody><tr><td><strong>Event field</strong></td><td><strong>Data type</strong></td><td><strong>Indicator type</strong></td></tr><tr><td>action_external_hostname</td><td>String</td><td>Domain</td></tr><tr><td>dns_query_name</td><td>String</td><td>Domain</td></tr><tr><td>dst_action_external_hostname</td><td>String</td><td>Domain</td></tr><tr><td>action_file_sha256</td><td>String</td><td>File hash</td></tr><tr><td>action_process_image_sha256</td><td>String</td><td>File hash</td></tr><tr><td>attachments.hash_str</td><td>String nested in attachments array of records</td><td>File hash</td></tr><tr><td>actor_process_image_sha256</td><td>String</td><td>File hash</td></tr><tr><td>causality_actor_process_image_sha256</td><td>String</td><td>File hash</td></tr><tr><td>os_actor_process_image_sha256</td><td>String</td><td>File hash</td></tr><tr><td>action_local_ip</td><td>String</td><td>IP</td></tr><tr><td>action_remote_ip</td><td>String</td><td>IP</td></tr><tr><td>caller_ip</td><td>String</td><td>IP</td></tr><tr><td>sender_ip</td><td>String</td><td>IP</td></tr><tr><td>decoded_urls_data.url_name</td><td>String nested in decoded_urls_data array of records</td><td>URL</td></tr></tbody></table>
