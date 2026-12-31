# Cloud Consumption Dashboard
> Retrieve workload consumption data per asset type, over time, and in a paginated details grid.
Applies to: XSIAM CLOUD
src: xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard, cortex-cloud-api/cloud-consumption-dashboard/cloud-consumption-dashboard

Cloud Consumption dashboard data — one endpoint per dashboard widget.

## Consumption per asset type

> Returns workload consumption for the selected time window, aggregated by asset type (e.g. \`HOST\`, \`SERVERLESS-FUNCTION\`, \`CLOUD\_BUCKET\`) and returned as one data series per cloud provider. This powers the \`consumptionPerAssetType\` horizontal stacked-bar widget on the Cloud Consumption dashboard.\
> \
> The request body uses the shared \`DashboardFilters\` schema: a required time window plus optional \`cloud\_providers\`, \`cloud\_account\_ids\`, and \`asset\_group\_ids\` filters.

Server: `https://api-{{fqdn}}`: Production API server

Authentication:
- `bearerAuth` (type http, scheme bearer, bearerFormat JWT): JWT token for API authentication

Tag `Consumption`

**POST** `/platform/cloud-consumption/v1/per-asset-type/` (getConsumptionPerAssetType)
Request body (application/json, required): Time window and optional dashboard filters, wrapped in `request_data`.:
- `request_data` (`DashboardFilters`, required)
Responses:
- 200: Per-asset-type bar chart data
  - `PerAssetTypeResponse`
- 400: Bad Request — the request body fails validation (missing required fields, wrong type, value out of range, unknown cloud provider, etc).
  - `BadRequestError`
- 401: Unauthorized — invalid or missing authentication credentials.
  - `ErrorResponse`
- 403: Forbidden — the API key lacks `Cloud Consumption Command Center: View` permission.
  - `ErrorResponse`
- 404: Not Found — the tenant isn't eligible for the Cloud Consumption dashboard. This happens when the dashboard is disabled, the tenant has no Cloud Posture or Cloud Runtime Security license, or fewer than seven days of consumption data have been collected.
  - `ErrorResponse`
- 429: Too Many Requests — rate limit exceeded.
  - `ErrorResponse`
- 500: Internal Server Error — an unexpected error occurred on the server.
  - `ErrorResponse`

Schemas:
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
- `PerAssetTypeResponse` (object): Public-API envelope for `per-asset-type`. The `data` field is an array with one entry per cloud provider; each entry carries the per-asset-type workload counts for that provider.
  - Public-API envelope for `per-asset-type`. The `data` field is an array with one entry per cloud provider; each entry carries the per-asset-type workload counts for that provider.
  - `data` (array of `ProviderAssetTypeBreakdown`, required): One entry per cloud provider, each with its per-asset-type workload counts.
- `BadRequestError` (object): Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue.
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code.
      - `err_extra` (string, required): Additional error details.
- `ErrorResponse` (object): Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - `reply` (object, required)
    - `err_code` (integer, required): HTTP status code.
    - `err_extra` (string): Additional error details if available.
    - `err_msg` (string, required): Error message describing what went wrong.
- `AssetTypeCount` (object): Workload count for a single asset type within a cloud provider.
  - Workload count for a single asset type within a cloud provider.
  - `asset_type` (string, required): Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
  - `workload_count` (number double, required): Workload count for this asset type and provider.
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `ProviderAssetTypeBreakdown` (object): Per-asset-type workload counts for a single cloud provider.
  - Per-asset-type workload counts for a single cloud provider.
  - `asset_types` (array of `AssetTypeCount`, required): Workload count per asset type for this provider. Asset types with no workloads are reported with a `workload_count` of 0.
  - `cloud_provider` (string, required): Cloud-provider name.

## Consumption over time (line chart)

> Returns a daily consumption time series for the selected time window, powering the \`consumptionOverTime\` line-chart widget on the Cloud Consumption dashboard.\
> \
> By default the response contains three series: \`used\` (actual daily consumption), \`average\` (90-day rolling average), and \`purchased\` (the purchased entitlement baseline). When \`by\_cloud\_provider\` is \`true\`, the single \`used\` series is replaced by one \`used\` series per cloud provider (e.g. \`AWS\`, \`GCP\`, \`AZURE\`), while the \`average\` and \`purchased\` series are unchanged.\
> \
> The request body extends the shared \`DashboardFilters\` schema (required time window plus optional \`cloud\_providers\`, \`cloud\_account\_ids\`, and \`asset\_group\_ids\` filters) with the \`by\_cloud\_provider\` flag.

Server: `https://api-{{fqdn}}`: Production API server

Authentication:
- `bearerAuth` (type http, scheme bearer, bearerFormat JWT): JWT token for API authentication

Tag `Consumption`

**POST** `/platform/cloud-consumption/v1/over-time/` (getConsumptionOverTime)
Request body (application/json, required): Time window, optional dashboard filters, and the `by_cloud_provider` flag, wrapped in `request_data`.:
- `request_data` (`OverTimeRequest`, required)
Responses:
- 200: Over-time line chart data
  - `OverTimeResponse`
- 400: Bad Request — the request body fails validation (missing required fields, wrong type, value out of range, unknown cloud provider, etc).
  - `BadRequestError`
- 401: Unauthorized — invalid or missing authentication credentials.
  - `ErrorResponse`
- 403: Forbidden — the API key lacks `Cloud Consumption Command Center: View` permission.
  - `ErrorResponse`
- 404: Not Found — the tenant isn't eligible for the Cloud Consumption dashboard. This happens when the dashboard is disabled, the tenant has no Cloud Posture or Cloud Runtime Security license, or fewer than seven days of consumption data have been collected.
  - `ErrorResponse`
- 429: Too Many Requests — rate limit exceeded.
  - `ErrorResponse`
- 500: Internal Server Error — an unexpected error occurred on the server.
  - `ErrorResponse`

Schemas:
- `OverTimeRequest` ()
  - allOf:
    - `DashboardFilters`
    - `by_cloud_provider` (boolean, default `false`): When `true`, the `used` series is replaced by one series per cloud provider; the `average` and `purchased` series remain unchanged.
- `OverTimeResponse` (object): Public-API envelope for `over-time`. The `data` object contains the daily consumption time series.
  - Public-API envelope for `over-time`. The `data` object contains the daily consumption time series.
  - `data` (object, required)
    - `series` (array of `LineChartSeries`, required): Array of time series. When `by_cloud_provider` is false the array contains exactly `used`, `average`, `purchased`. When true the `used` entry is replaced by one entry per cloud provider.
- `BadRequestError` (object): Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue.
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code.
      - `err_extra` (string, required): Additional error details.
- `ErrorResponse` (object): Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - `reply` (object, required)
    - `err_code` (integer, required): HTTP status code.
    - `err_extra` (string): Additional error details if available.
    - `err_msg` (string, required): Error message describing what went wrong.
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
- `LineChartSeries` (object)
  - `display_name` (string, required): Human-readable name for the series.
  - `name` (string, required): Series identifier (`used`, `average`, `purchased`, or a cloud-provider name when `by_cloud_provider=true`).
  - `points` (array of `TimeSeriesPoint`, required): Ordered time-series points.
- `TimeSeriesPoint` (object): A single point in a consumption time series.
  - A single point in a consumption time series.
  - `timestamp` (integer int64, required): Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
  - `value` (number double, required): Workload value at this timestamp.

## Consumption details grid

> Returns detailed per-cloud-account consumption rows — one row per (cloud account, snapshot day) combination, with the workload count for every asset type. This powers the \`consumptionDetails\` grid widget on the Cloud Consumption dashboard.\
> \
> The request body extends the shared \`DashboardFilters\` schema (required time window plus optional \`cloud\_providers\`, \`cloud\_account\_ids\`, and \`asset\_group\_ids\` filters) with pagination (\`offset\` / \`limit\`, where \`limit\` is at most 500) and an optional single-column \`sort\` specification. The response includes total row counts so clients can build paginators.

Server: `https://api-{{fqdn}}`: Production API server

Authentication:
- `bearerAuth` (type http, scheme bearer, bearerFormat JWT): JWT token for API authentication

Tag `Consumption`

**POST** `/platform/cloud-consumption/v1/details/` (getConsumptionDetails)
Request body (application/json, required): Time window, optional dashboard filters, pagination, and sort, wrapped in `request_data`.:
- `request_data` (`DetailsRequest`, required)
Responses:
- 200: Paginated details rows
  - `DetailsResponse`
- 400: Bad Request — the request body fails validation (missing required fields, wrong type, value out of range, unknown cloud provider, etc).
  - `BadRequestError`
- 401: Unauthorized — invalid or missing authentication credentials.
  - `ErrorResponse`
- 403: Forbidden — the API key lacks `Cloud Consumption Command Center: View` permission.
  - `ErrorResponse`
- 404: Not Found — the tenant isn't eligible for the Cloud Consumption dashboard. This happens when the dashboard is disabled, the tenant has no Cloud Posture or Cloud Runtime Security license, or fewer than seven days of consumption data have been collected.
  - `ErrorResponse`
- 429: Too Many Requests — rate limit exceeded.
  - `ErrorResponse`
- 500: Internal Server Error — an unexpected error occurred on the server.
  - `ErrorResponse`

Schemas:
- `DetailsRequest` ()
  - allOf:
    - `DashboardFilters`
    - `limit` (integer, minimum 1, maximum 500, default `100`): Optional. Maximum number of rows to return in a single page. Must be between 1 and 500 inclusive. Defaults to `100`.
    - `offset` (integer, minimum 0, default `0`): Optional. Zero-based index of the first row to return, used for pagination. Defaults to `0` (the first row).
    - `sort` (`SortRequest`)
- `DetailsResponse` (object): Public-API envelope for `details`: the paginated rows are returned in `data`, and the count totals are returned in `metadata`.
  - Public-API envelope for `details`: the paginated rows are returned in `data`, and the count totals are returned in `metadata`.
  - `data` (array of `ConsumptionDetailsRow`, required): The paginated consumption-details rows.
  - `metadata` (object, required)
    - `filter_count` (integer, required, minimum 0): Total number of rows matching the request filters across all pages (before pagination is applied).
    - `total_count` (integer, required, minimum 0): Total number of rows available in the whole system before any pagination is applied.
- `BadRequestError` (object): Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue.
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code.
      - `err_extra` (string, required): Additional error details.
- `ErrorResponse` (object): Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - `reply` (object, required)
    - `err_code` (integer, required): HTTP status code.
    - `err_extra` (string): Additional error details if available.
    - `err_msg` (string, required): Error message describing what went wrong.
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `ConsumptionDetailsRow` (object): A single row in the consumption-details grid. Column names are UPPER_CASE per be3 convention; hyphenated names match the internal table schema.
  - A single row in the consumption-details grid. Column names are UPPER_CASE per be3 convention; hyphenated names match the internal table schema.
  - `AGENT-CAAS` (number double, required)
  - `AGENT_HOST` (number double, required)
  - `ASM` (number double, required): Attack Surface Management asset count.
  - `CLOUD_ACCOUNT_NAME` (string, required)
  - `CLOUD_BUCKET` (number double, required)
  - `CLOUD_PROVIDER` (`CloudProvider`, required)
  - `CONTAINER-IMAGE` (number double, required)
  - `DBAAS_TB_STORED` (number double, required): DBaaS terabytes stored.
  - `HOST` (number double, required): Host count (scanned VMs without containers).
  - `MANAGED-CLOUD-DATABASE` (number double, required)
  - `ON-PREMISE-DATA-ASSET` (number double, required)
  - `SAAS_USERS` (number double, required)
  - `SERVERLESS-FUNCTION` (number double, required)
  - `TOTAL_WORKLOAD_COUNT` (number double, required): Total billable workload units for this cloud account.
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
- `SortRequest` (object): Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - `field` (string, minLength 1): Optional. Name of the column to sort on. Must match one of the column names in `ConsumptionDetailsRow` (e.g. `TOTAL_WORKLOAD_COUNT`). When omitted, the server's default sort column is used.
  - `order` (string, default `ASC`, enum: ASC, DESC): Optional. Sort direction (case-sensitive): `ASC` for ascending or `DESC` for descending. Defaults to `ASC`.
