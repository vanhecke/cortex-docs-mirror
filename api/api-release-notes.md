# What's new in this release
Applies to: AGENTIX
Other versions: CLOUD `api-release-notes~cloud.md`; XDR `api-release-notes~xdr.md`; XSIAM `api-release-notes~xsiam.md`
src: agentix-api/api-release-notes

* API Release Notes for Cortex AgentiX
  * Cortex AgentiX 1.5

## Cortex AgentiX 1.5

| Product Name | Details |
|---|---|
| Cortex AgentiX Platform | **Updated Paths** - `POST /public_api/v1/correlations/insert`, `/get`, and `/delete`: Corrected required fields, enum values, and types. Added `action`, `alert_type`, `alert_domain`, and `lookup_mapping`, and made `crontab` required. - `POST /public_api/v1/scheduled_queries/list`, `/insert`, and `/delete`: The required permission is now **Search > Scheduled Queries** (View for list; View/Edit for insert and delete), instead of Instance Administrator. - `POST /public_api/v1/dashboards/get`, `/insert`, and `/delete`: The required permission is now **Dashboards &#x26; Reports > Dashboards**, instead of Instance Administrator. - `POST /public_api/v1/widgets/insert` and `/delete`: The required permission is now **Dashboards &#x26; Reports > Dashboards > Create Dashboards** or **Dashboards &#x26; Reports > Reports > Create Report Templates** for insert, and **Dashboards &#x26; Reports > Dashboards** or **Dashboards &#x26; Reports > Reports** for delete, instead of Instance Administrator. - `POST /public_api/v1/widgets/get`: Corrected the required permission to **Dashboards &#x26; Reports > Dashboards** or **Dashboards &#x26; Reports > Reports**. - `POST /public_api/v1/dashboards/insert`: Added `dynamic_layout`. - `POST /public_api/v1/dashboards/get`: The response now includes `dynamic_layout`. - `POST /public_api/v1/api_keys/get_api_keys`: Added the `sort`, `search_from`, and `search_to` request parameters, so you can retrieve more than the first 100 API keys. The response fields are now documented as `DATA`, `FILTER_COUNT`, and `TOTAL_COUNT`, which is what the API returns.
|
| IAM Platform | **Updated Paths** - `GET /platform/iam/v1/user-group` and `POST /platform/iam/v1/user-group`: Clarified how roles are inherited through nested user groups.
|
