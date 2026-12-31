# Integration datasets
> Dataset names for specific third-party and Palo Alto Networks integrations.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/integration-datasets, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/datasets-and-presets/integration-datasets

The following integrations write to datasets with fixed names. A dataset is available only when the integration is configured.

[only XSIAM]

| Source | Dataset | Notes |
|---|---|---|
| Active Directory via Cloud Identity Engine | `pan_dss_raw` | You must set up a Cloud Identity Engine (previously called Directory Sync Service (DSS)). Otherwise, you will not have a `pan_dss_raw` dataset. For more information, see [Set up Cloud Identity Engine](../../../../onboard-cortex-xsiam/deployment-steps/set-up-cloud-identity-engine.md). |
| Azure Event Hub | `MSFT_Azure_raw` | All logs |
| Azure Event Hub | `cloud_audit_logs` | Normalized and enriched audit logs |
| Azure Network Watcher | `MSFT_Azure_raw` | All logs |
| Azure Network Watcher | `xdr_data` with the `network_story` preset | Normalized and enriched flow logs |
| BeyondTrust Privilege Management Cloud | `beyondtrust_privilege_management_raw` | |
| Box | `box_admin_logs_raw` | Events (admin\_logs) |
| Box | `box_shield_alerts_raw` | Box Shield alerts |
| Box | `box_users_raw` | Users |
| Box | `box_groups_raw` | Groups |
| Cisco ASA | `cisco_asa_raw` | Cisco ASA firewalls or Cisco AnyConnect VPN |
| Corelight Zeek | `corelight_zeek_raw` | |
| Cortex XDR Collectors | `panw_xdrc_raw` | |
| CrowdStrike FDR | `crowdstrike_falcon_incident_raw` | |
| CrowdStrike FDR | `crowdstrike_fdr_raw` | |
| CSV files in shared Windows directory | Custom dataset | Select from pre-existing user-created datasets or add a new dataset. |
| Dropbox | `dropbox_events_raw` | Events |
| Dropbox | `dropbox_members_devices_raw` | Member devices |
| Dropbox | `dropbox_users_raw` | Users |
| Dropbox | `dropbox_groups_raw` | Groups |
| Forcepoint DLP | `forcepoint_dlp_endpoint_raw` | |
| Google Cloud Platform (GCP) logs | `google_cloud_logging_raw` | All log types |
| Google Cloud Platform (GCP) logs | `cloud_audit_logs` | Normalized and enriched audit logs |
| Google Cloud Platform (GCP) logs | `xdr_data` with the `network_story` preset | Normalized and enriched network flow logs |
| Google Workspace | `google_workspace_admin_console_raw` | Admin Console |
| Google Workspace | `google_workspace_alerts_raw` | Alerts |
| Google Workspace | `google_workspace_chat_raw` | Google Chat |
| Google Workspace | `google_workspace_chrome_raw` | Google Chrome |
| Google Workspace | `google_workspace_drive_raw` | Google Drive |
| Google Workspace | `google_gmail_raw` | Emails |
| Google Workspace | `google_workspace_enterprise_groups_raw` | Enterprise Groups |
| Google Workspace | `google_workspace_login_raw` | Login |
| Google Workspace | `google_workspace_rules_raw` | Rules |
| Google Workspace | `google_workspace_saml_raw` | SAML |
| Google Workspace | `google_workspace_token_raw` | Token |
| Google Workspace | `google_workspace_user_accounts_raw` | User Accounts |
| Microsoft 365 (email) | `msft_o365_emails_raw` | |
| Microsoft 365 (email) | `msft_o365_users_raw` | |
| Microsoft 365 (email) | `msft_o365_groups_raw` | |
| Microsoft 365 (email) | `msft_o365_devices_raw` | |
| Microsoft 365 (email) | `msft_o365_mailboxes_raw` | |
| Microsoft 365 (email) | `msft_o365_rules_raw` | |
| Microsoft 365 (email) | `msft_o365_contacts_raw` | |
| Microsoft Defender for Endpoint | `msft_defender_raw` | |
| Microsoft Office 365 | `msft_o365_azure_ad_raw` | Azure AD Activity Logs audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_exchange_online_raw` | Exchange Online audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_sharepoint_online_raw` | SharePoint Online audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_dlp_raw` | DLP audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_general_raw` | General audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_emails_raw` | Emails via Microsoft Graph API |
| Microsoft Office 365 | `msft_azure_ad_raw` | Azure AD authentication events from Microsoft Graph API |
| Microsoft Office 365 | `msft_azure_ad_audit_raw` | Azure AD audit events from Microsoft Graph API |
| Microsoft Office 365 | `msft_graph_security_alerts_raw` | Alerts from Microsoft Graph Security API |
| NetFlow | `ip_flow_ip_flow_raw` | Default. When configured, uses the format `<Vendor>_<Product>_raw`. |
| Okta | `okta_sso_raw` | |
| OneLogin | `onelogin_events_raw` | Log collection |
| OneLogin | `onelogin_users_raw` | Directory |
| OneLogin | `onelogin_groups_raw` | Directory |
| OneLogin | `onelogin_apps_raw` | Directory |
| PANW IoT Security | `panw_iot_security_alerts_raw` | Alerts |
| PANW IoT Security | `panw_iot_security_devices_raw` | Devices |
| PANW NGFW | `panw_ngfw_raw` | |
| PANW NGFW | `panw_ngfw_auth_raw` | Authentication logs |
| PANW NGFW | `panw_ngfw_config_raw` | Configuration logs. Prisma Access firewalls do not send configuration logs to the Structured Log Storage (SLS). |
| PANW NGFW | `panw_ngfw_filedata_raw` | File data logs |
| PANW NGFW | `panw_ngfw_globalprotect_raw` | GlobalProtect logs |
| PANW NGFW | `panw_ngfw_hipmatch_raw` | HIP match logs |
| PANW NGFW | `panw_ngfw_system_raw` | System logs |
| PANW NGFW | `panw_ngfw_threat_raw` | Threat logs |
| PANW NGFW | `panw_ngfw_traffic_raw` | Traffic logs |
| PANW NGFW | `panw_ngfw_tunnel_raw` | Tunnel logs |
| PANW NGFW | `panw_ngfw_url_raw` | URL logs. This dataset uses the query field names described in the [Cortex schema](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference.html) documentation. |
| PANW NGFW | `panw_ngfw_userid_raw` | User ID logs |
| PingFederate | `ping_identity_pingfederate_raw` | |
| PingOne for Enterprise | `pingone_sso_raw` | |
| Prisma Browser | `panw_prisma_access_browser_raw` | |
| Prisma Cloud | `prisma_cloud_raw` | |
| Prisma Cloud Compute | `prisma_cloud_compute_raw` | |
| Proofpoint Targeted Attack Protection | `proofpoint_tap_raw` | |
| Salesforce.com | `salesforce_account_raw` | |
| Salesforce.com | `salesforce_attachment_raw` | |
| Salesforce.com | `salesforce_audit_raw` | |
| Salesforce.com | `salesforce_connectedapplication_raw` | |
| Salesforce.com | `salesforce_contentdistribution_raw` | |
| Salesforce.com | `salesforce_contentfolder_raw` | |
| Salesforce.com | `salesforce_document_raw` | |
| Salesforce.com | `salesforce_eventlogfile_raw` | |
| Salesforce.com | `salesforce_group_raw` | |
| Salesforce.com | `salesforce_groupmember_raw` | |
| Salesforce.com | `salesforce_login_raw` | |
| Salesforce.com | `salesforce_permissionset_raw` | |
| Salesforce.com | `salesforce_profile_raw` | |
| Salesforce.com | `salesforce_tenantsecuritylogin_raw` | |
| Salesforce.com | `salesforce_tenantsecurityuserperm_raw` | |
| Salesforce.com | `salesforce_user_raw` | |
| Salesforce.com | `salesforce_useraccountteammember_raw` | |
| Salesforce.com | `salesforce_userrole_raw` | |
| SentinelOne DeepVisibility | `sentinelone_deep_visibility_raw` | |
| ServiceNow CMDB | `servicenow_cmdb_<table name>_raw` | A dataset is created for each table configured for data collection. |
| Windows DHCP using Elasticsearch Filebeat | `microsoft_dhcp_raw` | |
| Windows DNS Debug using Elasticsearch Filebeat | `microsoft_dns_raw` | Raw data |
| Windows DNS Debug using Elasticsearch Filebeat | `xdr_data` with the `network_story` preset | Normalized stories |
| Windows Event Collector (WEC) | `xdr_data` | |
| Windows Event Collector (WEC) | `microsoft_windows_raw` | |
| Windows event logs via Cortex XDR Windows agents | `microsoft_windows_raw` | |
| Workday | `workday_workday_raw` | |
| Zscaler Cloud Firewall | `zscaler_nssfwlog_raw` | ZIA firewall logs |
| Zscaler Cloud Firewall | `zscaler_nssweblog_raw` | ZIA web logs |
| Zscaler Cloud Firewall | `zscaler_zpa_raw` | ZPA |

[/only]

[only XDR]

| Source | Dataset | Notes |
|---|---|---|
| Active Directory via Cloud Identity Engine | `pan_dss_raw` | You must set up a Cloud Identity Engine (previously called Directory Sync Service (DSS)). Otherwise, you will not have a `pan_dss_raw` dataset. For more information, see [Set up Cloud Identity Engine](../../../../configure-cortex-xdr/configure-and-deploy-cortex-xdr/set-up-cloud-identity-engine.md). |
| Amazon S3 | `aws_s3_raw` | All audit logs |
| Amazon S3 | `cloud_audit_logs` | Normalized and enriched audit logs |
| Amazon S3 | `<Vendor>_<Product>_raw` | Generic logs |
| Amazon S3 | `aws_s3_raw` | All network flow logs |
| Amazon S3 | `xdr_data` with the `network_story` preset | Normalized and enriched network flow logs |
| Azure Event Hub | `MSFT_Azure_raw` | All logs |
| Azure Event Hub | `cloud_audit_logs` | Normalized and enriched audit logs |
| Azure Network Watcher | `MSFT_Azure_raw` | All logs |
| Azure Network Watcher | `xdr_data` with the `network_story` preset | Normalized and enriched flow logs |
| BeyondTrust Privilege Management Cloud | `beyondtrust_privilege_management_raw` | |
| Box | `box_admin_logs_raw` | Events (admin\_logs) |
| Box | `box_shield_alerts_raw` | Box Shield alerts |
| Box | `box_users_raw` | Users |
| Box | `box_groups_raw` | Groups |
| Cisco ASA | `cisco_asa_raw` | Cisco ASA firewalls or Cisco AnyConnect VPN |
| Corelight Zeek | `corelight_zeek_raw` | |
| Cortex XDR Collectors | `panw_xdrc_raw` | |
| CSV files in shared Windows directory | Custom dataset | Select from pre-existing user-created datasets or add a new dataset. |
| Dropbox | `dropbox_events_raw` | Events |
| Dropbox | `dropbox_members_devices_raw` | Member devices |
| Dropbox | `dropbox_users_raw` | Users |
| Dropbox | `dropbox_groups_raw` | Groups |
| Forcepoint DLP | `forcepoint_dlp_endpoint_raw` | |
| Google Cloud Platform (GCP) logs | `google_cloud_logging_raw` | All log types |
| Google Cloud Platform (GCP) logs | `cloud_audit_logs` | Normalized and enriched audit logs |
| Google Cloud Platform (GCP) logs | `xdr_data` with the `network_story` preset | Normalized and enriched network flow logs |
| Google Workspace | `google_workspace_admin_console_raw` | Admin Console |
| Google Workspace | `google_workspace_alerts_raw` | Alerts |
| Google Workspace | `google_workspace_chat_raw` | Google Chat |
| Google Workspace | `google_workspace_chrome_raw` | Google Chrome |
| Google Workspace | `google_workspace_drive_raw` | Google Drive |
| Google Workspace | `google_gmail_raw` | Emails |
| Google Workspace | `google_workspace_enterprise_groups_raw` | Enterprise Groups |
| Google Workspace | `google_workspace_login_raw` | Login |
| Google Workspace | `google_workspace_rules_raw` | Rules |
| Google Workspace | `google_workspace_saml_raw` | SAML |
| Google Workspace | `google_workspace_token_raw` | Token |
| Google Workspace | `google_workspace_user_accounts_raw` | User Accounts |
| Microsoft 365 (email) | `msft_o365_emails_raw` | |
| Microsoft 365 (email) | `msft_o365_users_raw` | |
| Microsoft 365 (email) | `msft_o365_groups_raw` | |
| Microsoft 365 (email) | `msft_o365_devices_raw` | |
| Microsoft 365 (email) | `msft_o365_mailboxes_raw` | |
| Microsoft 365 (email) | `msft_o365_rules_raw` | |
| Microsoft 365 (email) | `msft_o365_contacts_raw` | |
| Microsoft Office 365 | `msft_o365_azure_ad_raw` | Azure AD Activity Logs audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_exchange_online_raw` | Exchange Online audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_sharepoint_online_raw` | SharePoint Online audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_dlp_raw` | DLP audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_general_raw` | General audit events from the Management Activity API |
| Microsoft Office 365 | `msft_o365_emails_raw` | Emails via Microsoft Graph API |
| Microsoft Office 365 | `msft_azure_ad_raw` | Azure AD authentication events from Microsoft Graph API |
| Microsoft Office 365 | `msft_azure_ad_audit_raw` | Azure AD audit events from Microsoft Graph API |
| Microsoft Office 365 | `msft_graph_security_alerts_raw` | Alerts from Microsoft Graph Security API |
| NetFlow | `ip_flow_ip_flow_raw` | Default. When configured, uses the format `<Vendor>_<Product>_raw`. |
| Okta | `okta_sso_raw` | |
| OneLogin | `onelogin_events_raw` | Log collection |
| OneLogin | `onelogin_users_raw` | Directory |
| OneLogin | `onelogin_groups_raw` | Directory |
| OneLogin | `onelogin_apps_raw` | Directory |
| PANW IoT Security | `panw_iot_security_alerts_raw` | Alerts |
| PANW IoT Security | `panw_iot_security_devices_raw` | Devices |
| PANW NGFW | `panw_ngfw_raw` | |
| PANW NGFW | `panw_ngfw_auth_raw` | [Authentication logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-auth-log) |
| PANW NGFW | `panw_ngfw_config_raw` | [Configuration logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/common-logs/common-config-log). Prisma Access firewalls do not send configuration logs to the Structured Log Storage (SLS). |
| PANW NGFW | `panw_ngfw_filedata_raw` | [File data logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-file-data-log) |
| PANW NGFW | `panw_ngfw_globalprotect_raw` | [GlobalProtect logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-globalprotect-log) |
| PANW NGFW | `panw_ngfw_hipmatch_raw` | [HIP match logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-hipmatch-log) |
| PANW NGFW | `panw_ngfw_system_raw` | [System logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/common-logs/common-system-log) |
| PANW NGFW | `panw_ngfw_threat_raw` | [Threat logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-threat-log) |
| PANW NGFW | `panw_ngfw_traffic_raw` | [Traffic logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-traffic-log) |
| PANW NGFW | `panw_ngfw_tunnel_raw` | [Tunnel logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-tunnel-log) |
| PANW NGFW | `panw_ngfw_url_raw` | [URL logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-url-log). This dataset uses the query field names described in the [Cortex schema](https://docs.paloaltonetworks.com/cortex/cortex-data-lake/log-forwarding-schema-reference.html) documentation. |
| PANW NGFW | `panw_ngfw_userid_raw` | [User ID logs](https://docs.paloaltonetworks.com/strata-logging-service/log-reference/network-logs/network-userid-log) |
| PingFederate | `ping_identity_pingfederate_raw` | |
| PingOne for Enterprise | `pingone_sso_raw` | |
| Prisma Browser | `panw_prisma_access_browser_raw` | |
| Prisma Cloud | `prisma_cloud_raw` | |
| Prisma Cloud Compute | `prisma_cloud_compute_raw` | |
| Proofpoint Targeted Attack Protection | `proofpoint_tap_raw` | |
| Salesforce.com | `salesforce_account_raw` | |
| Salesforce.com | `salesforce_attachment_raw` | |
| Salesforce.com | `salesforce_audit_raw` | |
| Salesforce.com | `salesforce_connectedapplication_raw` | |
| Salesforce.com | `salesforce_contentdistribution_raw` | |
| Salesforce.com | `salesforce_contentfolder_raw` | |
| Salesforce.com | `salesforce_document_raw` | |
| Salesforce.com | `salesforce_eventlogfile_raw` | |
| Salesforce.com | `salesforce_group_raw` | |
| Salesforce.com | `salesforce_groupmember_raw` | |
| Salesforce.com | `salesforce_login_raw` | |
| Salesforce.com | `salesforce_permissionset_raw` | |
| Salesforce.com | `salesforce_profile_raw` | |
| Salesforce.com | `salesforce_tenantsecuritylogin_raw` | |
| Salesforce.com | `salesforce_tenantsecurityuserperm_raw` | |
| Salesforce.com | `salesforce_user_raw` | |
| Salesforce.com | `salesforce_useraccountteammember_raw` | |
| Salesforce.com | `salesforce_userrole_raw` | |
| SentinelOne DeepVisibility | `sentinelone_deep_visibility_raw` | |
| ServiceNow CMDB | `servicenow_cmdb_<table name>_raw` | A dataset is created for each table configured for data collection. |
| Windows DHCP using Elasticsearch Filebeat | `microsoft_dhcp_raw` | |
| Windows DNS Debug using Elasticsearch Filebeat | `microsoft_dns_raw` | Raw data |
| Windows DNS Debug using Elasticsearch Filebeat | `xdr_data` with the `network_story` preset | Normalized stories |
| Windows Event Collector (WEC) | `xdr_data` | |
| Windows Event Collector (WEC) | `microsoft_windows_raw` | |
| Windows event logs via Cortex XDR Windows agents | `microsoft_windows_raw` | |
| Workday | `workday_workday_raw` | |
| Zscaler Cloud Firewall | `zscaler_nssfwlog_raw` | ZIA firewall logs |
| Zscaler Cloud Firewall | `zscaler_nssweblog_raw` | ZIA web logs |
| Zscaler Cloud Firewall | `zscaler_zpa_raw` | ZPA |

[/only]
