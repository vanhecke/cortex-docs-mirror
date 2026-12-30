# Datasets and presets

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-runtime, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Part: 3 of 3
|
| PANW NGFW                                                                                                                                              | `panw_ngfw_raw`
Supports the following logs.
- [Authentication Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-authentication-log.html): `panw_ngfw_auth_raw`
- [Configuration Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/common-logs/common-configuration-log): `panw_ngfw_config_raw` &gt; **Note:** &gt; Prisma Access firewalls do not send configuration logs to the Structured Log Storage (SLS).
- [File Data Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-file-log.html): `panw_ngfw_filedata_raw`
- [Global Protect Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-globalprotect-log.html): `panw_ngfw_globalprotect_raw`
- [Hipmatch Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-hip-match-log.html): `panw_ngfw_hipmatch_raw`
- [System Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/common-logs/common-system-log.html): `panw_ngfw_system_raw`
- [Threat Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-threat-log.html): `panw_ngfw_threat_raw`
- [Traffic Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-traffic-log.html): `panw_ngfw_traffic_raw`
- *[URL Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-url-log.html): `panw_ngfw_url_raw`
- [User ID Logs](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference/network-logs/network-userid-log.html): `panw_ngfw_userid_raw`
- [Tunnel Logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-tunnel-log): `panw_ngfw_tunnel_raw`
- [Configuration Logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/common-logs/common-configuration-log): `panw_ngfw_config_raw`
*These datasets use the query field names as described in the [Cortex schema](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference.html) documentation.
 |
| PingFederate                                                                                                                                           | `ping_identity_pingfederate_raw`
|
| PingOne for Enterprise                                                                                                                                 | `pingone_sso_raw`
|
| Playbook runs                                                                                                                                          | `playbook_runs`
|
| Playbook tasks                                                                                                                                         | `playbook_tasks`
|
| Prisma Browser                                                                                                                                         | `panw_prisma_access_browser_raw`
|
| Prisma Cloud                                                                                                                                           | `prisma_cloud_raw`
|
| Prisma Cloud Compute                                                                                                                                   | `prisma_cloud_compute_raw`
|
| Proofpoint Targeted Attack Protection                                                                                                                  | `proofpoint_tap_raw`
|
| Scripts and commands metrics                                                                                                                           | `scripts_and_commands_metrics`
|
| SentinelOne DeepVisibility                                                                                                                             | `sentinelone_deep_visibility_raw`
|
| ServiceNow CMDB                                                                                                                                        | A ServiceNow CMDB dataset is created for each table configured for data collection using the format `servicenow_cmdb__raw`.
|
| Salesforce.com                                                                                                                                         | - `salesforce_connectedapplication_raw`
- `salesforce_permissionset_raw`
- `salesforce_profile_raw`
- `salesforce_groupmember_raw`
- `salesforce_group_raw`
- `salesforce_user_raw`
- `salesforce_userrole_raw`
- `salesforce_document_raw`
- `salesforce_contentfolder_raw`
- `salesforce_attachment_raw`
- `salesforce_contentdistribution_raw`
- `salesforce_tenantsecuritylogin_raw`
- `salesforce_useraccountteammember_raw`
- `salesforce_tenantsecurityuserperm_raw`
- `salesforce_account_raw`
- `salesforce_audit_raw`
- `salesforce_login_raw`
- `salesforce_eventlogfile_raw`
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Syslog/CEF                                                                                                                                             | `<cefvendor>_<cefproduct>_raw`
|
| USB devices connect and disconnect events reported by the agent                                                                                        | `xdr_data`
&gt; **Note:**
&gt; - You can query in XQL for this data and build widgets based on the `xdr_data` dataset or using the preset `device_control`.
&gt; - To view in an XQL query these events, the Device Configuration of the endpoint profile must be set to Block. Otherwise, the USB events are not captured. The events are also captured when a group of device types are blocked on the endpoints with a permanent or temporary exception in place. For more information, see [Ingest Connect and Disconnect Events of USB Devices] in [Device control](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-9975c6ae-5ab4-f038-1a7f-2a1f9c3d12c8).

|
| VPN logs (subset of `xdr_data`)                                                                                                                        | VPN logs, such as GlobalProtect: `vpn_logs`
&gt; **Note:**
&gt; The fields contained in this dataset are a subset of the fields in the `xdr_data` dataset.

|
| Windows Endpoints using Cortex XDR Forensics Add-on                                                                                                    | - `forensics_amcache`
- `forensics_application_resource_usage`
- `forensics_arp_cache`
- `forensics_background_activity_monitor`
- `forensics_chrome_history`
- `forensics_cid_size_mru`
- `forensics_command_history`
- `forensics_dns_cache`
- `forensics_edge_anaheim_history`
- `forensics_edge_spartan_history`
- `forensics_event_log`
- `forensics_file_access`
- `forensics_file_listing`
- `forensics_firefox_history`
- `forensics_handles`
- `forensics_hosts_file`
- `forensics_internet_explorer_history`
- `forensics_jumplist`
- `forensics_last_visited_pidl_mru`
- `forensics_log_me_in`
- `forensics_net_sessions`
- `forensics_network`
- `forensics_network_connectivity_usage`
- `forensics_network_data_usage`
- `forensics_open_save_pidl_mru`
- `forensics_port_listing`
- `forensics_prefetch`
- `forensics_process_execution`
- `forensics_process_listing`
- `forensics_psreadline`
- `forensics_recent_files`
- `forensics_recentfilecache`
- `forensics_recycle_bin`
- `forensics_registry`
- `forensics_remote_access`
- `forensics_seven_zip_folder_history`
- `forensics_shellbags`
- `forensics_shimcache`
- `forensics_team_viewer`
- `forensics_typed_paths`
- `forensics_typed_urls`
- `forensics_user_access_logging`
- `forensics_user_assist`
- `forensics_windows_activities`
- `forensics_winrar_arc_history`
- `forensics_word_wheel_query`
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Windows event logs via Cortex XDR Windows agents                                                                                                       | `microsoft_windows_raw`
|
| Windows Event Collector (WEC)                                                                                                                          | - `xdr_data`
- `microsoft_windows_raw`

|
| Windows DHCP using Elasticsearch Filebeat                                                                                                              | `microsoft_dhcp_raw`
|
| Windows DNS Debug using Elasticsearch Filebeat                                                                                                         | Raw Data
- `microsoft_dns_raw`
Normalized Stories
- `xdr_data` with the preset called `network_story`.

|
| Workday                                                                                                                                                | `workday_workday_raw`
|
| Zscaler Cloud Firewall                                                                                                                                 | ZIA
- Firewall logs: `zscaler_nssfwlog_raw`
- Web logs: `zscaler_nssweblog_raw`
ZPA
- `zscaler_zpa_raw`

|

</cefproduct></cefvendor><table name=""></table></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor>

**Presets**

Presets provide predefined collections of `xdr_data` fields organized for specific use cases, such as authentication, network traffic, or file operations. Presets act as predefined views or "stories" (for example, `authentication_story` and `network_story`) that combine disparate events and logs into a common, easy-to-read schema.

#### Preset optimization principles

While presets offer convenience by pre-grouping fields, they are designed to provide "well-decorated" results rather than prioritized performance.

* **Performance vs. convenience**: For specific use cases where performance is the priority, it is often better to query `| dataset = xdr_data` directly with explicit filters (such as `filter event_type = ...`).
* **Best practices**: To optimize any query, always apply `filter` stages as early as possible and use the `fields` stage to select only the necessary columns.
* **Sorting**: Presets are sorted at random by the first one million results found.

#### Available story presets

Story presets stitch together agent events and log files into a common schema. You can now choose between standard and performance-optimized versions:

* **`authentication_story` and `network_story`**: Standard presets that include a de-duplication process to ensure unique results.
*   **`authentication_story_v2` and `network_story_v2`**: New versions designed for a major performance boost while preserving the exact same data structure.

    &gt; **Warning:**
&gt; ImportantThe V2 presets achieve faster processing times by avoiding the de-duplication process. Consequently, some queries may return more rows (representing older versions of a story) compared to the standard presets. You can choose the preset version that best fits your needs, whether you prioritize de-duplicated data or raw processing speed.

You use the `preset` keyword to specify a dataset in your query.
