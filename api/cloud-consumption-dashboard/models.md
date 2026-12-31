# Models
Applies to: XSIAM CLOUD
src: xsiam-api/cloud-consumption-dashboard/models, cortex-cloud-api/cloud-consumption-dashboard/models

## The CloudProvider object

Schemas:
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.

## The DashboardFilters object

Schemas:
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.

## The OverTimeRequest object

Schemas:
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
- `OverTimeRequest` ()
  - allOf:
    - `DashboardFilters`
    - `by_cloud_provider` (boolean, default `false`): When `true`, the `used` series is replaced by one series per cloud provider; the `average` and `purchased` series remain unchanged.

## The SortRequest object

Schemas:
- `SortRequest` (object): Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - `field` (string, minLength 1): Optional. Name of the column to sort on. Must match one of the column names in `ConsumptionDetailsRow` (e.g. `TOTAL_WORKLOAD_COUNT`). When omitted, the server's default sort column is used.
  - `order` (string, default `ASC`, enum: ASC, DESC): Optional. Sort direction (case-sensitive): `ASC` for ascending or `DESC` for descending. Defaults to `ASC`.

## The DetailsRequest object

Schemas:
- `CloudProvider` (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
  - (string, enum: active_directory, ahaio, akamai, alibaba_cloud, anthropic, asana, atlassian, att, automox, aws, aws_code_build, aws_code_commit, azure, azure_devops, azure_pipelines, azure_repos, bitbucket, bitbucket_datacenter, box, businessmap, celonis, charter_communications, checkmarx, circle_ci, cisco_duo, cisco_meraki, clickup, cloudflare, cortex_cli, couchbase, coveo, cursor, databricks, datadog, docker, docker_hub, entraid, fastly, gainsight, gcp, github, github_actions, github_enterprise, gitlab, gitlab_ci, gitlab_container_registry, gitlab_self_managed, glean, google, google_workspace, harbor, harness, hcp_tfc_run_tasks, hcp_tfe_run_tasks, ibm_cloud, incapsula, intercom, jamf_pro, jenkins, jfrog_artifactory, jumpcloud, kustomer, lastpass, microsoft, microsoft_365, microsoft_office_365, monday, mongodb_atlas, mulesoft, mural, nintex, not_applicable, oci, okta, on_prem, openai, openshift, oracle, other, pagerduty, panw, ping_identity, pipedrive, qualtrics, rackspace, redis_labs, salesforce, sap_ariba, semgrep, sentryio, servicenow, shopify, slack, snowflake, snyk, sonarqube, sonatype, splunk, sumologic, veracode, vmware, workday, wrike, youtrack): Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
- `DashboardFilters` (object): Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields). The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
  - `asset_group_ids` (array of string): Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
  - `cloud_account_ids` (array of string): Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
  - `cloud_providers` (array of `CloudProvider`): Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
  - `from_time` (integer int64, required, minimum 0): Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
  - `to_time` (integer int64, required, minimum 1): End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
- `DetailsRequest` ()
  - allOf:
    - `DashboardFilters`
    - `limit` (integer, minimum 1, maximum 500, default `100`): Optional. Maximum number of rows to return in a single page. Must be between 1 and 500 inclusive. Defaults to `100`.
    - `offset` (integer, minimum 0, default `0`): Optional. Zero-based index of the first row to return, used for pagination. Defaults to `0` (the first row).
    - `sort` (`SortRequest`)
- `SortRequest` (object): Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
  - `field` (string, minLength 1): Optional. Name of the column to sort on. Must match one of the column names in `ConsumptionDetailsRow` (e.g. `TOTAL_WORKLOAD_COUNT`). When omitted, the server's default sort column is used.
  - `order` (string, default `ASC`, enum: ASC, DESC): Optional. Sort direction (case-sensitive): `ASC` for ascending or `DESC` for descending. Defaults to `ASC`.

## The PerAssetTypeResponse object

Schemas:
- `AssetTypeCount` (object): Workload count for a single asset type within a cloud provider.
  - Workload count for a single asset type within a cloud provider.
  - `asset_type` (string, required): Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
  - `workload_count` (number double, required): Workload count for this asset type and provider.
- `PerAssetTypeResponse` (object): Public-API envelope for `per-asset-type`. The `data` field is an array with one entry per cloud provider; each entry carries the per-asset-type workload counts for that provider.
  - Public-API envelope for `per-asset-type`. The `data` field is an array with one entry per cloud provider; each entry carries the per-asset-type workload counts for that provider.
  - `data` (array of `ProviderAssetTypeBreakdown`, required): One entry per cloud provider, each with its per-asset-type workload counts.
- `ProviderAssetTypeBreakdown` (object): Per-asset-type workload counts for a single cloud provider.
  - Per-asset-type workload counts for a single cloud provider.
  - `asset_types` (array of `AssetTypeCount`, required): Workload count per asset type for this provider. Asset types with no workloads are reported with a `workload_count` of 0.
  - `cloud_provider` (string, required): Cloud-provider name.

## The ProviderAssetTypeBreakdown object

Schemas:
- `AssetTypeCount` (object): Workload count for a single asset type within a cloud provider.
  - Workload count for a single asset type within a cloud provider.
  - `asset_type` (string, required): Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
  - `workload_count` (number double, required): Workload count for this asset type and provider.
- `ProviderAssetTypeBreakdown` (object): Per-asset-type workload counts for a single cloud provider.
  - Per-asset-type workload counts for a single cloud provider.
  - `asset_types` (array of `AssetTypeCount`, required): Workload count per asset type for this provider. Asset types with no workloads are reported with a `workload_count` of 0.
  - `cloud_provider` (string, required): Cloud-provider name.

## The AssetTypeCount object

Schemas:
- `AssetTypeCount` (object): Workload count for a single asset type within a cloud provider.
  - Workload count for a single asset type within a cloud provider.
  - `asset_type` (string, required): Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
  - `workload_count` (number double, required): Workload count for this asset type and provider.

## The OverTimeResponse object

Schemas:
- `LineChartSeries` (object)
  - `display_name` (string, required): Human-readable name for the series.
  - `name` (string, required): Series identifier (`used`, `average`, `purchased`, or a cloud-provider name when `by_cloud_provider=true`).
  - `points` (array of `TimeSeriesPoint`, required): Ordered time-series points.
- `OverTimeResponse` (object): Public-API envelope for `over-time`. The `data` object contains the daily consumption time series.
  - Public-API envelope for `over-time`. The `data` object contains the daily consumption time series.
  - `data` (object, required)
    - `series` (array of `LineChartSeries`, required): Array of time series. When `by_cloud_provider` is false the array contains exactly `used`, `average`, `purchased`. When true the `used` entry is replaced by one entry per cloud provider.
- `TimeSeriesPoint` (object): A single point in a consumption time series.
  - A single point in a consumption time series.
  - `timestamp` (integer int64, required): Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
  - `value` (number double, required): Workload value at this timestamp.

## The LineChartSeries object

Schemas:
- `LineChartSeries` (object)
  - `display_name` (string, required): Human-readable name for the series.
  - `name` (string, required): Series identifier (`used`, `average`, `purchased`, or a cloud-provider name when `by_cloud_provider=true`).
  - `points` (array of `TimeSeriesPoint`, required): Ordered time-series points.
- `TimeSeriesPoint` (object): A single point in a consumption time series.
  - A single point in a consumption time series.
  - `timestamp` (integer int64, required): Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
  - `value` (number double, required): Workload value at this timestamp.

## The TimeSeriesPoint object

Schemas:
- `TimeSeriesPoint` (object): A single point in a consumption time series.
  - A single point in a consumption time series.
  - `timestamp` (integer int64, required): Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
  - `value` (number double, required): Workload value at this timestamp.

## The DetailsResponse object

Schemas:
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
- `DetailsResponse` (object): Public-API envelope for `details`: the paginated rows are returned in `data`, and the count totals are returned in `metadata`.
  - Public-API envelope for `details`: the paginated rows are returned in `data`, and the count totals are returned in `metadata`.
  - `data` (array of `ConsumptionDetailsRow`, required): The paginated consumption-details rows.
  - `metadata` (object, required)
    - `filter_count` (integer, required, minimum 0): Total number of rows matching the request filters across all pages (before pagination is applied).
    - `total_count` (integer, required, minimum 0): Total number of rows available in the whole system before any pagination is applied.

## The ConsumptionDetailsRow object

Schemas:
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

## The BadRequestError object

Schemas:
- `BadRequestError` (object): Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
  - `data` (object, required)
    - `err_msg` (string, required): Error message describing the issue.
    - `metadata` (object, required)
      - `err_code` (integer, required): HTTP error code.
      - `err_extra` (string, required): Additional error details.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object): Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
  - `reply` (object, required)
    - `err_code` (integer, required): HTTP status code.
    - `err_extra` (string): Additional error details if available.
    - `err_msg` (string, required): Error message describing what went wrong.
