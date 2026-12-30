# Models

Path: Cortex XSIAM APIs > Cloud Consumption Dashboard > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-consumption-dashboard/models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-consumption-dashboard/models
Applies to: Cortex XSIAM, Cortex Cloud
Part: 3 of 3

## The OverTimeResponse object

```yaml
components:
  schemas:
    OverTimeResponse:
      type: object
      description: Public-API envelope for `over-time`. The `data` object contains the daily consumption time series.
      required:
      - data
      additionalProperties: false
      properties:
        data:
          type: object
          required:
          - series
          properties:
            series:
              type: array
              items:
                "$ref": "#/components/schemas/LineChartSeries"
              description: Array of time series. When `by_cloud_provider` is false the array contains exactly `used`, `average`, `purchased`. When true the `used` entry is replaced by one entry per cloud provider.
    LineChartSeries:
      type: object
      required:
      - name
      - display_name
      - points
      properties:
        name:
          type: string
          description: Series identifier (`used`, `average`, `purchased`, or a cloud-provider name when `by_cloud_provider=true`).
        display_name:
          type: string
          description: Human-readable name for the series.
        points:
          type: array
          description: Ordered time-series points.
          items:
            "$ref": "#/components/schemas/TimeSeriesPoint"
    TimeSeriesPoint:
      type: object
      description: A single point in a consumption time series.
      required:
      - timestamp
      - value
      properties:
        timestamp:
          type: integer
          format: int64
          description: Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
        value:
          type: number
          format: double
          description: Workload value at this timestamp.
```

## The LineChartSeries object

```yaml
components:
  schemas:
    LineChartSeries:
      type: object
      required:
      - name
      - display_name
      - points
      properties:
        name:
          type: string
          description: Series identifier (`used`, `average`, `purchased`, or a cloud-provider name when `by_cloud_provider=true`).
        display_name:
          type: string
          description: Human-readable name for the series.
        points:
          type: array
          description: Ordered time-series points.
          items:
            "$ref": "#/components/schemas/TimeSeriesPoint"
    TimeSeriesPoint:
      type: object
      description: A single point in a consumption time series.
      required:
      - timestamp
      - value
      properties:
        timestamp:
          type: integer
          format: int64
          description: Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
        value:
          type: number
          format: double
          description: Workload value at this timestamp.
```

## The TimeSeriesPoint object

```yaml
components:
  schemas:
    TimeSeriesPoint:
      type: object
      description: A single point in a consumption time series.
      required:
      - timestamp
      - value
      properties:
        timestamp:
          type: integer
          format: int64
          description: Point timestamp in **epoch seconds** (UTC midnight of the day), consistent with the request's `from_time`/`to_time`.
        value:
          type: number
          format: double
          description: Workload value at this timestamp.
```

## The DetailsResponse object

```yaml
components:
  schemas:
    DetailsResponse:
      type: object
      description: 'Public-API envelope for `details`: the paginated rows are returned in `data`, and the count totals are returned in `metadata`.'
      required:
      - data
      - metadata
      additionalProperties: false
      properties:
        data:
          type: array
          description: The paginated consumption-details rows.
          items:
            "$ref": "#/components/schemas/ConsumptionDetailsRow"
        metadata:
          type: object
          required:
          - total_count
          - filter_count
          properties:
            total_count:
              type: integer
              minimum: 0
              description: Total number of rows available in the whole system before any pagination is applied.
            filter_count:
              type: integer
              minimum: 0
              description: Total number of rows matching the request filters across all pages (before pagination is applied).
    ConsumptionDetailsRow:
      type: object
      description: A single row in the consumption-details grid. Column names are UPPER_CASE per be3 convention; hyphenated names match the internal table schema.
      required:
      - CLOUD_PROVIDER
      - CLOUD_ACCOUNT_NAME
      - HOST
      - SERVERLESS-FUNCTION
      - CLOUD_BUCKET
      - MANAGED-CLOUD-DATABASE
      - DBAAS_TB_STORED
      - SAAS_USERS
      - ON-PREMISE-DATA-ASSET
      - ASM
      - AGENT_HOST
      - AGENT-CAAS
      - CONTAINER-IMAGE
      - TOTAL_WORKLOAD_COUNT
      properties:
        CLOUD_PROVIDER:
          "$ref": "#/components/schemas/CloudProvider"
        CLOUD_ACCOUNT_NAME:
          type: string
        HOST:
          type: number
          format: double
          description: Host count (scanned VMs without containers).
        SERVERLESS-FUNCTION:
          type: number
          format: double
        CLOUD_BUCKET:
          type: number
          format: double
        MANAGED-CLOUD-DATABASE:
          type: number
          format: double
        DBAAS_TB_STORED:
          type: number
          format: double
          description: DBaaS terabytes stored.
        SAAS_USERS:
          type: number
          format: double
        ON-PREMISE-DATA-ASSET:
          type: number
          format: double
        ASM:
          type: number
          format: double
          description: Attack Surface Management asset count.
        AGENT_HOST:
          type: number
          format: double
        AGENT-CAAS:
          type: number
          format: double
        CONTAINER-IMAGE:
          type: number
          format: double
        TOTAL_WORKLOAD_COUNT:
          type: number
          format: double
          description: Total billable workload units for this cloud account.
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

## The ConsumptionDetailsRow object

```yaml
components:
  schemas:
    ConsumptionDetailsRow:
      type: object
      description: A single row in the consumption-details grid. Column names are UPPER_CASE per be3 convention; hyphenated names match the internal table schema.
      required:
      - CLOUD_PROVIDER
      - CLOUD_ACCOUNT_NAME
      - HOST
      - SERVERLESS-FUNCTION
      - CLOUD_BUCKET
      - MANAGED-CLOUD-DATABASE
      - DBAAS_TB_STORED
      - SAAS_USERS
      - ON-PREMISE-DATA-ASSET
      - ASM
      - AGENT_HOST
      - AGENT-CAAS
      - CONTAINER-IMAGE
      - TOTAL_WORKLOAD_COUNT
      properties:
        CLOUD_PROVIDER:
          "$ref": "#/components/schemas/CloudProvider"
        CLOUD_ACCOUNT_NAME:
          type: string
        HOST:
          type: number
          format: double
          description: Host count (scanned VMs without containers).
        SERVERLESS-FUNCTION:
          type: number
          format: double
        CLOUD_BUCKET:
          type: number
          format: double
        MANAGED-CLOUD-DATABASE:
          type: number
          format: double
        DBAAS_TB_STORED:
          type: number
          format: double
          description: DBaaS terabytes stored.
        SAAS_USERS:
          type: number
          format: double
        ON-PREMISE-DATA-ASSET:
          type: number
          format: double
        ASM:
          type: number
          format: double
          description: Attack Surface Management asset count.
        AGENT_HOST:
          type: number
          format: double
        AGENT-CAAS:
          type: number
          format: double
        CONTAINER-IMAGE:
          type: number
          format: double
        TOTAL_WORKLOAD_COUNT:
          type: number
          format: double
          description: Total billable workload units for this cloud account.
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

## The BadRequestError object

```yaml
components:
  schemas:
    BadRequestError:
      type: object
      description: Bad-request error envelope, matching the 4xx (400) error body used by `/platform/iam/v1/` (e.g. `RoleCreatedBadRequest`). The `data` object carries `err_msg` plus a nested `metadata` object with `err_extra` and `err_code`.
      required:
      - data
      additionalProperties: false
      properties:
        data:
          type: object
          required:
          - err_msg
          - metadata
          properties:
            err_msg:
              type: string
              description: Error message describing the issue.
            metadata:
              type: object
              required:
              - err_extra
              - err_code
              properties:
                err_extra:
                  type: string
                  description: Additional error details.
                err_code:
                  type: integer
                  description: HTTP error code.
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      description: Cortex public-API error envelope used for `401`/`403`/`404` responses, matching the `reply`-based body used by `/platform/iam/v1/` (e.g. `Unauthorized`, `UnauthorizedImproperPermissions`).
      required:
      - reply
      additionalProperties: false
      properties:
        reply:
          type: object
          required:
          - err_msg
          - err_code
          properties:
            err_msg:
              type: string
              description: Error message describing what went wrong.
            err_extra:
              type: string
              nullable: true
              description: Additional error details if available.
            err_code:
              type: integer
              description: HTTP status code.
```
