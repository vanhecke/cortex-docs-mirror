# Ingest logs and data from Google Workspace

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Vendor-specific data sources and connectors > Google > Google Workspace > Ingest logs and data from Google Workspace
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/ingest-logs-and-data-from-google-workspace
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/google/google-workspace/ingest-logs-and-data-from-google-workspace
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: Collect Google Workspace data with Cortex Cloud.
Part: 4 of 4

### Data visualization and analysis

When Cortex Cloud begins receiving logs, the app creates a new dataset for the different types of data that you are collecting, which you can use to initiate XQL Search queries. For example queries, refer to the in-app XQL Library.

For all logs, Cortex Cloud can generate Cortex Cloud issues for Correlation Rules only, when relevant from Google Workspace logs.

For the different types of data you can collect using the Google Workspace data collector, the following table lists the different datasets, vendors, and products automatically configured, and whether the data is normalized.

| Data type | Dataset | Vendor | Product | Normalized data |
| --- | --- | --- | --- | --- |
| Google Chrome | `google_workspace_chrome_raw` | Google | Workspace Chrome | — |
| Admin console | `google_workspace_admin_console_raw` | Google | Workspace Admin Console | When relevant, Cortex Cloud normalizes Admin Console audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Google Chat | `google_workspace_chat_raw` | Google | Workspace Chat | — |
| Enterprise groups | `google_workspace_enterprise_groups_raw` | Google | Workspace Enterprise Groups | When relevant, Cortex Cloud normalizes Enterprise Group audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Login | `google_workspace_login_raw` | Google | Workspace Login | When relevant, Cortex Cloud normalizes Login audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Rules | `google_workspace_rules_raw` | Google | Workspace Rules | When relevant, Cortex Cloud normalizes Rules audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Google Drive | `google_workspace_drive_raw` | Google | Workspace Drive | When relevant, Cortex Cloud normalizes Google drive audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Token | `google_workspace_token_raw` | Google | Workspace Token | When relevant, Cortex Cloud normalizes Token audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| User accounts | `google_workspace_user_accounts_raw` | Google | Workspace User Accounts | — |
| SAML | `google_workspace_saml_raw` | Google | Workspace SAML | When relevant, Cortex Cloud normalizes SAML audit logs into authentication stories. All SaaS audit logs are collected in a dataset called `saas_audit_logs` and specific relevant events are collected in the `authentication_story` preset for the `xdr_data` dataset. |
| Alerts | `google_workspace_alerts_raw` | Google | Workspace Alerts | — |
| Emails | `google_gmail_raw` | Google | Gmail | — |
