# What's new in this release

Path: Cortex AgentiX APIs > What's new in this release
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/api-release-notes
Products: cortex-agentix
* [API Release Notes for Cortex AgentiX](#api-release-notes-for-cortex-agentix)
  * [Cortex AgentiX 1.5](#cortex-agentix-1.5)

## Cortex AgentiX 1.5

**Cortex AgentiX Platform**
- Details: **Updated Paths**- `POST /public_api/v1/correlations/insert`, `/get`, and `/delete`: Corrected required fields, enum values, and types. Added `action`, `alert_type`, `alert_domain`, and `lookup_mapping`, and made `crontab` required.- `POST /public_api/v1/scheduled_queries/list`, `/insert`, and `/delete`: The required permission is now **Search > Scheduled Queries** (View for list; View/Edit for insert and delete), instead of Instance Administrator.- `POST /public_api/v1/dashboards/get`, `/insert`, and `/delete`: The required permission is now **Dashboards & Reports > Dashboards**, instead of Instance Administrator.- `POST /public_api/v1/widgets/insert` and `/delete`: The required permission is now **Dashboards & Reports > Dashboards > Create Dashboards** or **Dashboards & Reports > Reports > Create Report Templates** for insert, and **Dashboards & Reports > Dashboards** or **Dashboards & Reports > Reports** for delete, instead of Instance Administrator.- `POST /public_api/v1/widgets/get`: Corrected the required permission to **Dashboards & Reports > Dashboards** or **Dashboards & Reports > Reports**.- `POST /public_api/v1/dashboards/insert`: Added `dynamic_layout`.- `POST /public_api/v1/dashboards/get`: The response now includes `dynamic_layout`.- `POST /public_api/v1/api_keys/get_api_keys`: Added the `sort`, `search_from`, and `search_to` request parameters, so you can retrieve more than the first 100 API keys. The response fields are now documented as `DATA`, `FILTER_COUNT`, and `TOTAL_COUNT`, which is what the API returns.

****
- Details: 

**IAM Platform**
- Details: **Updated Paths**- `GET /platform/iam/v1/user-group` and `POST /platform/iam/v1/user-group`: Clarified how roles are inherited through nested user groups.

****
- Details: 
