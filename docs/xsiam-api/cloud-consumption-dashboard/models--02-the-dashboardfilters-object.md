# Models

Path: Cortex XSIAM APIs > Cloud Consumption Dashboard > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-consumption-dashboard/models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-consumption-dashboard/models
Applies to: Cortex XSIAM, Cortex Cloud
Part: 2 of 3

## The DashboardFilters object

```yaml
components:
  schemas:
    DashboardFilters:
      type: object
      description: |-
        Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields).

        The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
      required:
      - from_time
      - to_time
      additionalProperties: false
      properties:
        from_time:
          type: integer
          format: int64
          minimum: 0
          description: Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
        to_time:
          type: integer
          format: int64
          minimum: 1
          description: End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
        cloud_providers:
          type: array
          items:
            "$ref": "#/components/schemas/CloudProvider"
          description: Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
        cloud_account_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
        asset_group_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
    CloudProvider:
      type: string
      description: Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
      enum:
      - active_directory
      - ahaio
      - akamai
      - alibaba_cloud
      - anthropic
      - asana
      - atlassian
      - att
      - automox
      - aws
      - aws_code_build
      - aws_code_commit
      - azure
      - azure_devops
      - azure_pipelines
      - azure_repos
      - bitbucket
      - bitbucket_datacenter
      - box
      - businessmap
      - celonis
      - charter_communications
      - checkmarx
      - circle_ci
      - cisco_duo
      - cisco_meraki
      - clickup
      - cloudflare
      - cortex_cli
      - couchbase
      - coveo
      - cursor
      - databricks
      - datadog
      - docker
      - docker_hub
      - entraid
      - fastly
      - gainsight
      - gcp
      - github
      - github_actions
      - github_enterprise
      - gitlab
      - gitlab_ci
      - gitlab_container_registry
      - gitlab_self_managed
      - glean
      - google
      - google_workspace
      - harbor
      - harness
      - hcp_tfc_run_tasks
      - hcp_tfe_run_tasks
      - ibm_cloud
      - incapsula
      - intercom
      - jamf_pro
      - jenkins
      - jfrog_artifactory
      - jumpcloud
      - kustomer
      - lastpass
      - microsoft
      - microsoft_365
      - microsoft_office_365
      - monday
      - mongodb_atlas
      - mulesoft
      - mural
      - nintex
      - not_applicable
      - oci
      - okta
      - on_prem
      - openai
      - openshift
      - oracle
      - other
      - pagerduty
      - panw
      - ping_identity
      - pipedrive
      - qualtrics
      - rackspace
      - redis_labs
      - salesforce
      - sap_ariba
      - semgrep
      - sentryio
      - servicenow
      - shopify
      - slack
      - snowflake
      - snyk
      - sonarqube
      - sonatype
      - splunk
      - sumologic
      - veracode
      - vmware
      - workday
      - wrike
      - youtrack
```

## The OverTimeRequest object

```yaml
components:
  schemas:
    OverTimeRequest:
      allOf:
      - "$ref": "#/components/schemas/DashboardFilters"
      - type: object
        additionalProperties: false
        properties:
          by_cloud_provider:
            type: boolean
            default: false
            description: When `true`, the `used` series is replaced by one series per cloud provider; the `average` and `purchased` series remain unchanged.
    DashboardFilters:
      type: object
      description: |-
        Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields).

        The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
      required:
      - from_time
      - to_time
      additionalProperties: false
      properties:
        from_time:
          type: integer
          format: int64
          minimum: 0
          description: Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
        to_time:
          type: integer
          format: int64
          minimum: 1
          description: End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
        cloud_providers:
          type: array
          items:
            "$ref": "#/components/schemas/CloudProvider"
          description: Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
        cloud_account_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
        asset_group_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
    CloudProvider:
      type: string
      description: Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
      enum:
      - active_directory
      - ahaio
      - akamai
      - alibaba_cloud
      - anthropic
      - asana
      - atlassian
      - att
      - automox
      - aws
      - aws_code_build
      - aws_code_commit
      - azure
      - azure_devops
      - azure_pipelines
      - azure_repos
      - bitbucket
      - bitbucket_datacenter
      - box
      - businessmap
      - celonis
      - charter_communications
      - checkmarx
      - circle_ci
      - cisco_duo
      - cisco_meraki
      - clickup
      - cloudflare
      - cortex_cli
      - couchbase
      - coveo
      - cursor
      - databricks
      - datadog
      - docker
      - docker_hub
      - entraid
      - fastly
      - gainsight
      - gcp
      - github
      - github_actions
      - github_enterprise
      - gitlab
      - gitlab_ci
      - gitlab_container_registry
      - gitlab_self_managed
      - glean
      - google
      - google_workspace
      - harbor
      - harness
      - hcp_tfc_run_tasks
      - hcp_tfe_run_tasks
      - ibm_cloud
      - incapsula
      - intercom
      - jamf_pro
      - jenkins
      - jfrog_artifactory
      - jumpcloud
      - kustomer
      - lastpass
      - microsoft
      - microsoft_365
      - microsoft_office_365
      - monday
      - mongodb_atlas
      - mulesoft
      - mural
      - nintex
      - not_applicable
      - oci
      - okta
      - on_prem
      - openai
      - openshift
      - oracle
      - other
      - pagerduty
      - panw
      - ping_identity
      - pipedrive
      - qualtrics
      - rackspace
      - redis_labs
      - salesforce
      - sap_ariba
      - semgrep
      - sentryio
      - servicenow
      - shopify
      - slack
      - snowflake
      - snyk
      - sonarqube
      - sonatype
      - splunk
      - sumologic
      - veracode
      - vmware
      - workday
      - wrike
      - youtrack
```

## The SortRequest object

```yaml
components:
  schemas:
    SortRequest:
      type: object
      description: Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
      additionalProperties: false
      properties:
        field:
          type: string
          minLength: 1
          description: Optional. Name of the column to sort on. Must match one of the column names in `ConsumptionDetailsRow` (e.g. `TOTAL_WORKLOAD_COUNT`). When omitted, the server's default sort column is used.
        order:
          type: string
          enum:
          - ASC
          - DESC
          default: ASC
          description: 'Optional. Sort direction (case-sensitive): `ASC` for ascending or `DESC` for descending. Defaults to `ASC`.'
```

## The DetailsRequest object

```yaml
components:
  schemas:
    DetailsRequest:
      allOf:
      - "$ref": "#/components/schemas/DashboardFilters"
      - type: object
        additionalProperties: false
        properties:
          offset:
            type: integer
            minimum: 0
            default: 0
            description: Optional. Zero-based index of the first row to return, used for pagination. Defaults to `0` (the first row).
          limit:
            type: integer
            minimum: 1
            maximum: 500
            default: 100
            description: Optional. Maximum number of rows to return in a single page. Must be between 1 and 500 inclusive. Defaults to `100`.
          sort:
            "$ref": "#/components/schemas/SortRequest"
    DashboardFilters:
      type: object
      description: |-
        Time window plus optional dashboard-level filters, shared by the `per-asset-type`, `over-time`, and `details` endpoints (the latter two extend this schema with their own fields).

        The requested window (`from_time` → `to_time`) must satisfy two rules: (1) `to_time` must be strictly greater than `from_time`, and (2) the total span may not exceed **one year** (`to_time - from_time <= 365 days`). Requests that violate either rule are rejected with HTTP 400. Only the most recent 12 months of consumption data are retained, so older windows return no data.
      required:
      - from_time
      - to_time
      additionalProperties: false
      properties:
        from_time:
          type: integer
          format: int64
          minimum: 0
          description: Start of the reporting window, in **epoch seconds**, inclusive. Interpreted as UTC midnight of that day; any sub-day precision is rounded down to the start of the day.
        to_time:
          type: integer
          format: int64
          minimum: 1
          description: End of the reporting window, in **epoch seconds**, inclusive. Must be strictly greater than `from_time`, and the span `to_time - from_time` must be less than or equal to one year (365 days). Interpreted as UTC midnight.
        cloud_providers:
          type: array
          items:
            "$ref": "#/components/schemas/CloudProvider"
          description: Optional. Restrict the response to these cloud providers. When omitted or `null`, all providers are included.
        cloud_account_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to these cloud-account IDs. When omitted or `null`, all cloud accounts are included.
        asset_group_ids:
          type: array
          items:
            type: string
          description: Optional. Restrict the response to assets belonging to these realm-only asset groups, identified by their asset-group IDs (as returned by the internal filter-options endpoint). When omitted or `null`, no asset-group filter is applied.
    CloudProvider:
      type: string
      description: Cloud provider identifier. Case-insensitive on input; values are matched against the providers configured for the tenant.
      enum:
      - active_directory
      - ahaio
      - akamai
      - alibaba_cloud
      - anthropic
      - asana
      - atlassian
      - att
      - automox
      - aws
      - aws_code_build
      - aws_code_commit
      - azure
      - azure_devops
      - azure_pipelines
      - azure_repos
      - bitbucket
      - bitbucket_datacenter
      - box
      - businessmap
      - celonis
      - charter_communications
      - checkmarx
      - circle_ci
      - cisco_duo
      - cisco_meraki
      - clickup
      - cloudflare
      - cortex_cli
      - couchbase
      - coveo
      - cursor
      - databricks
      - datadog
      - docker
      - docker_hub
      - entraid
      - fastly
      - gainsight
      - gcp
      - github
      - github_actions
      - github_enterprise
      - gitlab
      - gitlab_ci
      - gitlab_container_registry
      - gitlab_self_managed
      - glean
      - google
      - google_workspace
      - harbor
      - harness
      - hcp_tfc_run_tasks
      - hcp_tfe_run_tasks
      - ibm_cloud
      - incapsula
      - intercom
      - jamf_pro
      - jenkins
      - jfrog_artifactory
      - jumpcloud
      - kustomer
      - lastpass
      - microsoft
      - microsoft_365
      - microsoft_office_365
      - monday
      - mongodb_atlas
      - mulesoft
      - mural
      - nintex
      - not_applicable
      - oci
      - okta
      - on_prem
      - openai
      - openshift
      - oracle
      - other
      - pagerduty
      - panw
      - ping_identity
      - pipedrive
      - qualtrics
      - rackspace
      - redis_labs
      - salesforce
      - sap_ariba
      - semgrep
      - sentryio
      - servicenow
      - shopify
      - slack
      - snowflake
      - snyk
      - sonarqube
      - sonatype
      - splunk
      - sumologic
      - veracode
      - vmware
      - workday
      - wrike
      - youtrack
    SortRequest:
      type: object
      description: Optional single-column sort specification for the details endpoint. The entire `sort` object is optional; when omitted, the server applies its default ordering. When provided, `field` is also optional — if `field` is omitted, only `order` is considered against the default sort column.
      additionalProperties: false
      properties:
        field:
          type: string
          minLength: 1
          description: Optional. Name of the column to sort on. Must match one of the column names in `ConsumptionDetailsRow` (e.g. `TOTAL_WORKLOAD_COUNT`). When omitted, the server's default sort column is used.
        order:
          type: string
          enum:
          - ASC
          - DESC
          default: ASC
          description: 'Optional. Sort direction (case-sensitive): `ASC` for ascending or `DESC` for descending. Defaults to `ASC`.'
```

## The PerAssetTypeResponse object

```yaml
components:
  schemas:
    PerAssetTypeResponse:
      type: object
      description: Public-API envelope for `per-asset-type`. The `data` field is an array with one entry per cloud provider; each entry carries the per-asset-type workload counts for that provider.
      required:
      - data
      additionalProperties: false
      properties:
        data:
          type: array
          description: One entry per cloud provider, each with its per-asset-type workload counts.
          items:
            "$ref": "#/components/schemas/ProviderAssetTypeBreakdown"
    ProviderAssetTypeBreakdown:
      type: object
      description: Per-asset-type workload counts for a single cloud provider.
      required:
      - cloud_provider
      - asset_types
      properties:
        cloud_provider:
          type: string
          description: Cloud-provider name.
        asset_types:
          type: array
          description: Workload count per asset type for this provider. Asset types with no workloads are reported with a `workload_count` of 0.
          items:
            "$ref": "#/components/schemas/AssetTypeCount"
    AssetTypeCount:
      type: object
      description: Workload count for a single asset type within a cloud provider.
      required:
      - asset_type
      - workload_count
      properties:
        asset_type:
          type: string
          description: Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
        workload_count:
          type: number
          format: double
          description: Workload count for this asset type and provider.
```

## The ProviderAssetTypeBreakdown object

```yaml
components:
  schemas:
    ProviderAssetTypeBreakdown:
      type: object
      description: Per-asset-type workload counts for a single cloud provider.
      required:
      - cloud_provider
      - asset_types
      properties:
        cloud_provider:
          type: string
          description: Cloud-provider name.
        asset_types:
          type: array
          description: Workload count per asset type for this provider. Asset types with no workloads are reported with a `workload_count` of 0.
          items:
            "$ref": "#/components/schemas/AssetTypeCount"
    AssetTypeCount:
      type: object
      description: Workload count for a single asset type within a cloud provider.
      required:
      - asset_type
      - workload_count
      properties:
        asset_type:
          type: string
          description: Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
        workload_count:
          type: number
          format: double
          description: Workload count for this asset type and provider.
```

## The AssetTypeCount object

```yaml
components:
  schemas:
    AssetTypeCount:
      type: object
      description: Workload count for a single asset type within a cloud provider.
      required:
      - asset_type
      - workload_count
      properties:
        asset_type:
          type: string
          description: Asset-type label (e.g. `Scanned VM`, `Scanned CaaS instances`).
        workload_count:
          type: number
          format: double
          description: Workload count for this asset type and provider.
```

