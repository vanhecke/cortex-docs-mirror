# Datasets and presets

Path: Cortex Cloud Runtime Security > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-runtime, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Part: 2 of 3
### Building queries in XQL

When building queries in XQL, keep the following in mind about datasets:

* Use the `dataset` keyword to specify a dataset on your query.
* Create custom datasets using the `target` stage.
* Dataset names can use uppercase characters, but in queries dataset names are always treated as if they are lowercase. In addition, dataset names are supported using different languages, numbers (**`0-9`**), and underscores (**`_`**). Yet, underscores cannot be the first character of the name.
* Upon ingestion, all fields are retained even fields with a null value. You can also use XQL to query parsing rules for null values.
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

### Available datasets

**Active Directory via Cloud Identity Engine**
- Dataset: `pan_dss_raw`
&gt; **Note:**
&gt; To set up this Cloud Identity Engine (previously called Directory Sync Service (DSS)) dataset, you need to set up a Cloud Identity Engine. Otherwise, you will not have a `pan_dss_raw` dataset. For more information, see [Set up Cloud Identity Engine](https://docs-cortex.paloaltonetworks.com/r/GD6sG6FlxDWxAn13_eZuUQ/c~Ez47XfCHk0H2jLU85Vgg).

|
| Asset groups                                                                                                                                           | `asset_groups`
|
| Provides metadata for asset groups. Use this dataset to retrieve the human-readable group name for use in queries, reports, and dashboards.
 |
|
| Issues table in Cortex XDR                                                                                                                             | issues
&gt; **Note:**
&gt; - `INFO` issues are not included in this dataset.
&gt; - The issue fields included in this dataset are limited to certain fields available in the API.

|
| Amazon S3                                                                                                                                              | - Audit logs - All logs: `aws_s3_raw` - Normalize and enrich audit logs: `cloud_audit_logs`
- Generic logs - `__raw`
- Network flow logs - All logs: `aws_s3_raw` - Normalize and enrich flow logs: `xdr_data` dataset with a preset called `network_story`

|
| Authentication logs (subset of xdr_data)                                                                                                              | Authentication logs, such as Okta: `auth_logs`
&gt; **Note:**
&gt; The fields contained in this dataset are a subset of the fields in the `xdr_data` dataset.

|
| AWS CloudTrail and Amazon CloudWatch                                                                                                                   | `<vendor>_<product>_raw`
|
| Azure Event Hub                                                                                                                                        | - All logs: `MSFT_Azure_raw`
- Normalize and enrich audit logs: `cloud_audit_logs`

|
| Azure Network Watcher                                                                                                                                  | - All logs: `MSFT_Azure_raw`
- Normalize and enrich flow logs: **xdr_data** dataset with a preset called **network_story**

|
| BeyondTrust Privilege Management Cloud                                                                                                                 | `beyondtrust_privilege_management_raw`
|
| Box                                                                                                                                                    | Events (admin_logs)
- `box_admin_logs_raw`
Box Shield Alerts
- `box_shield_alerts_raw`
Users
- `box_users_raw`
Groups
- `box_groups_raw`

|
| Checkpoint FW1/VPN1                                                                                                                                    | `<vendor>_<product>_raw`
|
| Cisco ASA                                                                                                                                              | Cisco ASA firewalls or Cisco AnyConnect VPN
- `cisco_asa_raw`

|
| Collector status change audit for collection integrations, custom collectors, and marketplace collectors.
| `collection_auditing`
|
| Corelight Zeek                                                                                                                                         | `corelight_zeek_raw`
|
| Correlation rule executions                                                                                                                            | `correlations_auditing`
|
| Cortex Data Lakes                                                                                                                                      | `xdr_data`
|
| Cortex XDR Collectors                                                                                                                                  | `panw_xdrc_raw`
|
| Cortex XDR Host Firewall enforcement events                                                                                                            | `host_firewall_events`
|
| CSV files in shared Windows directory                                                                                                                  | Custom datasets: Select from pre-existing user-created datasets or add a new dataset.
|
| Database data (MySQL, PostgreSQL, MSSQL, and Oracle)                                                                                                   | `<vendor>_<product>_raw`
|
| Data ingestion health metrics                                                                                                                          | Datasets:
- `data_ingestion_health`
&gt; **Note:**
&gt; IMPORTANT: This dataset will not be updated after June 2024. Use the `health_alerts` dataset instead.
- `metrics_source`
Presets:
- `data_ingestion_metrics` (this preset will be deprecated in the next release and replaced by metrics_view).
- `metrics_view`

|
| Dropbox                                                                                                                                                | Events
- `dropbox_events_raw`
Member Devices
- `dropbox_members_devices_raw`
Users
- `dropbox_users_raw`
Groups
- `dropbox_groups_raw`

|
| Elasticsearch Filebeat                                                                                                                                 | `<vendor>_<product>_raw`
|
| Elasticsearch Winlogbeat                                                                                                                               | `__raw`
&gt; **Note:**
&gt; If the vendor and product are not specified in the Winlogbeat profile’s configuration file, Cortex Cloud creates a default dataset called `microsoft_windows_raw`.

|
| Errors related to Parsing Rules and Data Model Rules                                                                                                   | `parsing_rules_errors`
|
| Errors related to event forwarding                                                                                                                     | `event_forwarding_errors`
|
| Forcepoint DLP                                                                                                                                         | `forcepoint_dlp_endpoint_raw`
|
| Fortinet Fortigate                                                                                                                                     | `<vendor>_<product>_raw`
|
| GlobalProtect access authentication logs                                                                                                               | `xdr_data`
&gt; **Note:**
&gt; To ensure GlobalProtect access authentication logs are sent to Cortex Cloud, verify that your PANW firewall’s Log Settings for GlobalProtect has the Cortex Data Lake checkbox selected.

|
| Google Cloud Platform (GCP) logs                                                                                                                       | - All log types: `google_cloud_logging_raw`
- Normalize and enrich audit and flow logs: `cloud_audit_logs` - Audit logs: `cloud_audit_logs` - Network flow logs: `xdr_data` dataset with a preset called `network_story`

|
| Google Kubernetes Engine (GKE)                                                                                                                         | `<vendor>_<product>_raw`
|
| Google Workspace                                                                                                                                       | - Google Chrome: `google_workspace_chrome_raw`
- Admin Console: `google_workspace_admin_console_raw`
- Google Chat: `google_workspace_chat_raw`
- Enterprise Groups: `google_workspace_enterprise_groups_raw`
- Login: `google_workspace_login_raw`
- Rules: `google_workspace_rules_raw`
- Google drive: `google_workspace_drive_raw`
- Token: `google_workspace_token_raw`
- User Accounts: `google_workspace_user_accounts_raw`
- SAML: `google_workspace_saml_raw`
- Alerts: `google_workspace_alerts_raw`
- Emails: `google_gmail_raw`

|
| Host Inventory and Vulnerability Assessment                                                                                                            | - Datasets - `host_inventory` - `va_cves` - `va_endpoints`
- Presets - `host_inventory` - `host_inventory_accessibility` - `host_inventory_applications` - `host_inventory_auto_runs` - `host_inventory_cpus` - `host_inventory_daemons` - `host_inventory_disks` - `host_inventory_drivers` - `host_inventory_endpoints` - `host_inventory_extensions` - `host_inventory_groups` - `host_inventory_kbs` - `host_inventory_mounts` - `host_inventory_services` - `host_inventory_shares` - `host_inventory_users` - `host_inventory_volumes` - `host_inventory_vss`
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Cases table in Cortex XDR                                                                                                                              | `cases`
|
| JSON or text logs from third-party source over HTTP                                                                                                    | `<vendor>_<product>_raw`
|
| Login logs (subset of xdr_data)                                                                                                                       | Login logs, such as WEC: `login_logs`
&gt; **Note:**
&gt; The fields contained in this dataset are a subset of the fields in the `xdr_data` dataset.

|
| Logs from third party source over FTP, FTPS, or SFTP                                                                                                   | `<vendor>_<product>_raw`
|
| Microsoft 365 (email)                                                                                                                                  | - `msft_o365_emails_raw`
- `msft_o365_users_raw`
- `msft_o365_groups_raw`
- `msft_o365_devices_raw`
- `msft_o365_mailboxes_raw`
- `msft_o365_rules_raw`
- `msft_o365_contacts_raw`

|
| Microsoft Office 365                                                                                                                                   | - Microsoft Office 365 audit events from Management Activity API: - Azure AD Activity Logs: `msft_o365_azure_ad_raw` - Exchange Online: `msft_o365_exchange_online_raw` - Sharepoint Online: `msft_o365_sharepoint_online_raw` - DLP: `msft_o365_dlp_raw` - General: `msft_o365_general_raw`
- Microsoft Office 365 emails via Microsoft’s Graph API: `msft_o365_emails_raw`
- Azure AD authentication events from Microsoft Graph API: `msft_azure_ad_raw`
- Azure AD audit events from Microsoft Graph API: `msft_azure_ad_audit_raw`
- Alerts from Microsoft Graph Security API: `msft_graph_security_alerts_raw`

|
| NetFlow                                                                                                                                                | - `ip_flow_ip_flow_raw` (default)
- When configured, uses the format `__raw`

|
| Network Share logs                                                                                                                                     | `<vendor>_<product>_raw`
|
| Okta                                                                                                                                                   | `okta_sso_raw`
|
| OneLogin                                                                                                                                               | Log collection
- `onelogin_events_raw`
Directory
- `onelogin_users_raw`
- `onelogin_groups_raw`
- `onelogin_apps_raw`

|
| PANW EDR                                                                                                                                               | `xdr_data`
|
| PANW IOT Security                                                                                                                                      | Alerts
- `panw_iot_security_alerts_raw`
Devices
- `panw_iot_security_devices_raw`

