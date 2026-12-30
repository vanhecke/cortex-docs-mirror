# Data source UUIDs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Cribl > Ingest data from Cribl > Data source UUIDs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/cribl/ingest-data-from-cribl/data-souce-uuids
Products: cortex-xsiam
Summary: View the Cribl catalog for the supported collectors.
Part: 4 of 4
### OneLogin

- Events: 22b23a3f9f1e49998645b683d5dc3a6f — `onelogin_events_raw` — Base URL: `https://.onelogin.com`
Endpoint: `/api/1/events``
For set up details, see [Ingest logs and data from OneLogin](../../onelogin/ingest-logs-and-data-from-onelogin.md).
- OneLogin: `onelogin_users_raw`
- OneLogin: `onelogin_groups_raw`
- OneLogin: `onelogin_apps_raw`

### PingID

| Product | UUID | Datasets | Collection Method |
| --- | --- | --- | --- |
| PingONE | 924951a8394b4605b1725f943292ab4f | `pingid_pingone_raw` | PingOne API: |
Base URL: `https://admin-api.pingone.com`
Endpoint: `/v3/reports/{account_id}/poll-subscriptions/{subscription_id}/events`
For set up details, see [Ingest authentication logs and data from PingOne](../../ping-identity/pingone/ingest-authentication-logs-and-data-from-pingone.md).
 |

### Proofpoint

| Product | UUID | Datasets | Collection Method |
| --- | --- | --- | --- |
| TAP | 3eefce0f791e4391a3643b8cf860a361 | `proofpoint_tap_raw` | API Base URL: `https://tap-api-v2.proofpoint.com` |
Resource Path: `/v2/siem/all`
For set up details, see [Ingest logs from Proofpoint Targeted Attack Protection](../../proofpoint/proofpoint-targeted-attack-protection/ingest-logs-from-proofpoint-targeted-attack-protection.md).
 |

### Salesforce: Salesforce logs

- ab109687acd24978aabcb7ad8b5742e3: `salesforce_login_raw`
- ab109687acd24978aabcb7ad8b5742e3: `salesforce_audit_raw`
- ab109687acd24978aabcb7ad8b5742e3: `salesforce_eventlogfile_raw`

### Salesforce: Salesforce snapshots

- addbf31a6372491e88d45934dff5b5b0: `salesforce_ConnectedApplication_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_PermissionSet_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_Profile_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_GroupMember_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_Group_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_User_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_UserRole_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_TenantSecurityLogin_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_UserAccountTeamMember_raw`
- addbf31a6372491e88d45934dff5b5b0: `salesforce_TenantSecurityUserPerm_raw`

### Sentinel One: Deep Visibility

| UUID | Datasets | Collection Method |
| --- | --- | --- |
| b9fa55e6fa564c709358425ce0f61517 | `sentinelone_deep_visibility_raw` | For set up details, see [Ingest raw EDR events from SentinelOne DeepVisibility](../../sentinelone/sentinelone-deepvisibility/ingest-raw-edr-events-from-sentinelone-deepvisibility.md). |
To enable analytics, contact [Customer Support](https://support.paloaltonetworks.com/Support/Index).
 |

### Service Now: CDMB

| UUID | Datasets | Collection Method |
| --- | --- | --- |
| 8b3e767247e44471a95e563378d0b9be | servicenow_cmdb_ |  |
*_raw*
 | ServiceNow Table API
Base URL: `https://{instance}.service-now.com`
`GET /api/now/table/{table_name}`
For set up details, see [Ingest data from ServiceNow CMDB](../../servicenow/servicenow-cdmb/ingest-data-from-servicenow-cmdb.md).
 |

Workday

| UUID | Datasets | Collection Method |
| --- | --- | --- |
| 00d4e740702d4eb2939a87c2318513dd | `workday_workday_raw` | Workday Report-as-a-Service (RaaS) |
Endpoint: Configurable Report URL
For set up details, see [Ingest report data from Workday](../../workday/ingest-report-data-from-workday.md).
 |
