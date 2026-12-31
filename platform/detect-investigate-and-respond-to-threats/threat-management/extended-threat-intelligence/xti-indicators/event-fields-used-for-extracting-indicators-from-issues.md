# Event fields used for extracting indicators from issues
> Reference the event fields used to extract indicators from issues.
Applies to: XSIAM XDR CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/event-fields-used-for-extracting-indicators-from-issues, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators/event-fields-used-for-extracting-indicators-from-issues, cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/xti-indicators/event-fields-used-for-extracting-indicators-from-issues, cortex-agentix/detect-investigate-and-respond-to-threats/extended-threat-intelligence/xti-indicators/event-fields-used-for-extracting-indicators-from-issues

Indicators are extracted from an issue based on either the artifacts or events of the issue. Specifically, they are extracted when:

* The indicator type is a _Domain_, _IP_, _Hash_, or _URL_; _or_
* At least one of the following event fields has a value:

| | | |
|---|---|---|
| **Event field** | **Data type** | **Indicator type** |
| action_external_hostname | String | Domain |
| dns_query_name | String | Domain |
| dst_action_external_hostname | String | Domain |
| action_file_sha256 | String | File hash |
| action_process_image_sha256 | String | File hash |
| attachments.hash_str | String nested in attachments array of records | File hash |
| actor_process_image_sha256 | String | File hash |
| causality_actor_process_image_sha256 | String | File hash |
| os_actor_process_image_sha256 | String | File hash |
| action_local_ip | String | IP |
| action_remote_ip | String | IP |
| caller_ip | String | IP |
| sender_ip | String | IP |
| decoded_urls_data.url_name | String nested in decoded_urls_data array of records | URL |
