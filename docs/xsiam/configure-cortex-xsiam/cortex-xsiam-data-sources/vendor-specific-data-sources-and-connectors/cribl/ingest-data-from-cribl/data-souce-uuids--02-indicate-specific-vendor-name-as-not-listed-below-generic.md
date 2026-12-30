# Data source UUIDs

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Cribl > Ingest data from Cribl > Data source UUIDs
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/cribl/ingest-data-from-cribl/data-souce-uuids
Products: cortex-xsiam
Summary: View the Cribl catalog for the supported collectors.
Part: 2 of 4
### Indicate specific vendor name as not listed below (Generic)

| Product | UUID | Datasets | Collection Method |
| --- | --- | --- | --- |
| Indicate specific product name as not listed below (Generic) | af01292940d7426594d3d3e55ae17ee0 |  |  |
Do not use this generic UUID when your data source is listed in this table.
 | \<Vendor>_\<Product>_raw |                   |

### Amazon

- AWS audit logs: c19f87b6262f48259b3d5d2a2c691802 — `amazon_aws_raw` — These AWS logs are collected via Amazon S3. To ensure compatibility, see [Ingest audit logs from AWS Cloud Trail](../../amazon/amazon-s3/ingest-audit-logs-from-aws-cloudtrail.md).
- AWS EKS: fb8a9d4922cb4095b76d71e921d2d999 — `amazon_eks_raw` — These AWS logs are collected via Amazon CloudWatch. To ensure collector compatibility, see [Ingest logs from Amazon CloudWatch](../../amazon/amazon-cloud-watch/ingest-logs-from-amazon-cloudwatch.md).
- AWS flow logs: 667083aa68544eee8b67cdd2d4cc327b — `amazon_aws_raw` — Flow logs sent through Cribl are ingested as raw data only (the `_raw_log` field in the `amazon_aws_raw` dataset). They are not normalized and do not appear in network stories. To normalize flow logs and use them in network stories, use the native Amazon S3 collector. For more information, see [Ingest network flow logs from Amazon S3](../../amazon/amazon-s3/ingest-network-flow-logs-from-amazon-s3.md).
- AWS generic logs: 0498f8a24de04b3e85102e742f6783f8 — `amazon_aws_raw` — These logs are collected via Amazon S3. To ensure collector compatibility, see [Ingest generic logs from Amazon S3](../../amazon/amazon-s3/ingest-generic-logs-from-amazon-s3.md).
- AWS prompt logs: a53edad7ef0c46ffb5037fb2e21520cb — `amazon_aws_raw` — For setup details, see [Prompt log collection in AWS](../../../../../detect-investigate-and-respond-to-threats/threat-management/analytics/ai-detection-and-response-in-cortex-xsiam-beta/collect-prompt-logs/prompt-log-collection-in-aws.md).
- AWS Route 53 logs: d57ae82c1e2a4d138fc34084d159b09e (old)
- AWS Route 53 logs: 0a7544038b444998a20e698669817e3d (new)

### Box

- Box: Events (admin_logs): `box_admin_logs_raw`
- Box: Box Shield Alerts: `box_shield_alerts_raw`
- Box: Users: `box_users_raw`
- Box: Groups: `box_groups_raw`

### CrowdStrike

| Product | UUID | Datasets | Collection Method |
| --- | --- | --- | --- |
| Falcon incident | 230b2b0233bf4327806af72e6e5769f3 | `crowdstrike_falcon_incident_raw` | Currently not supported by Cribl |
CrowdStrike Streaming API
Base URL: `https://api.crowdstrike.com` (or `api.us-2.crowdstrike.com`, `api.eu-1.crowdstrike.com`, etc.)
`GET /sensors/entities/datafeed/v2`
For setup details, see [Ingest alerts and metadata from CrowdStrike APIs](../../crowdstrike/crowdstrike-apis/ingest-alerts-and-metadata-from-crowdstrike-apis.md).
 |
| Hosts           | 8b673ac8e2f34b4a8dc14c22f0e6063b | `crowdstrike_hosts_raw`           | CrowdStrike Devices API
`GET /devices/queries/devices-scroll/v1`
`POST /devices/entities/devices/v2`
For setup details, see [Ingest alerts and metadata from CrowdStrike APIs](../../crowdstrike/crowdstrike-apis/ingest-alerts-and-metadata-from-crowdstrike-apis.md).
                                                                                                                                 |

### Dropbox

- Directory: `dropbox_members_devices_raw`
- Directory: `dropbox_users_raw`
- Directory: `dropbox_groups_raw`
- Events: a6322b2fd9e545e0a4223ba754c48fb9 — `dropbox_events_raw` — Base URL: `https://api.dropboxapi.com`
Endpoint: `/2/team_log/get_events`
For setup details, see [Ingest logs and data from Dropbox](../../dropbox/ingest-logs-and-data-from-dropbox.md).

### Google

- Cloud Logging (audit logs/flow logs): 00a8322c85e14beabfa7ad5f3d62db73 — `google_cloud_logging_raw` — For setup details, see [Ingest logs and data from a GCP Pub/Sub](../../google/google-cloud-platform/ingest-logs-and-data-from-a-gcp-pub-sub.md).
- Gmail: 8607490288d1407ba82b5c5ad9dc64a0 — `google_gmail_raw` — `GET https://gmail.googleapis.com/gmail/v1/users/{userId}/messages`
For setup details, see [Ingest logs and data from Google Workspace](../../google/google-workspace/ingest-logs-and-data-from-google-workspace.md).
- Workspace alerts: API Details
- API Name: Google Alert Center API
- Version: `v1beta1`
- Base URL: `https://alertcenter.googleapis.com`
- Endpoint: `/v1beta1/alerts`
- Method: `GET (List)`
- OAuth Scope: `https://www.googleapis.com/auth/apps.alerts`
- Workspace alerts: API Name: Google Alert Center API
- Workspace alerts: Version: `v1beta1`
- Workspace alerts: Base URL: `https://alertcenter.googleapis.com`
- Workspace alerts: Endpoint: `/v1beta1/alerts`
- Workspace alerts: Method: `GET (List)`
- Workspace alerts: OAuth Scope: `https://www.googleapis.com/auth/apps.alerts`
- Workspace alerts: Request Parameters
- filter: Used for incremental ingestion based on `createTime`.
- Format: `createTime >= "[TIMESTAMP_START]" AND createTime < "[TIMESTAMP_END]"`
- orderBy: `createTime asc`
- pageToken: Used for pagination.
- Workspace alerts: filter: Used for incremental ingestion based on `createTime`.
- Workspace alerts: Format: `createTime >= "[TIMESTAMP_START]" AND createTime < "[TIMESTAMP_END]"`
- Workspace alerts: orderBy: `createTime asc`
- Workspace alerts: pageToken: Used for pagination.
- Workspace alerts: Data Mapping
- Source: The full JSON response object from the `alerts` list.
- Destination: Each alert object is ingested as a single record.
- Workspace alerts: Source: The full JSON response object from the `alerts` list.
- Workspace alerts: Destination: Each alert object is ingested as a single record.
- Workspace ChromeOS devices: e82ae276e6b9442fa80920a03d2a38d6 — `google_workspace_chrome_raw` — `GET https://admin.googleapis.com/admin/directory/v1/customer/{customer}/devices/chromeos`
For setup details, see [Ingest logs and data from Google Workspace](../../google/google-workspace/ingest-logs-and-data-from-google-workspace.md).
- Workspace groups: 689ae8ef14e848e3855b81e91d8af9bc — `google_workspace_enterprise_groups_raw` — `GET https://admin.googleapis.com/admin/directory/v1/groups`
For setup details, see [Ingest logs and data from Google Workspace](../../google/google-workspace/ingest-logs-and-data-from-google-workspace.md).
- Workspace rules: 2621aaf3334a4147ae727afe84db31a9 — `google_workspace_rules_raw` — `GET https://gmail.googleapis.com/gmail/v1/users/{userId}/settings/filters`
For setup details, see [Ingest logs and data from Google Workspace](../../google/google-workspace/ingest-logs-and-data-from-google-workspace.md).
- Workspace users: 359ecd845fa54caab6ddb4b7c7a2764d — `google_workspace_user_acounts_raw` — `GET https://admin.googleapis.com/admin/directory/v1/users/{userKey}`
For setup details, see [Ingest logs and data from Google Workspace](../../google/google-workspace/ingest-logs-and-data-from-google-workspace.md).

