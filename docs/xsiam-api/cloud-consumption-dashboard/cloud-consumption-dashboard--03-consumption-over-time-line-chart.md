# Cloud Consumption Dashboard

Path: Cortex XSIAM APIs > Cloud Consumption Dashboard
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-consumption-dashboard/cloud-consumption-dashboard
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Retrieve workload consumption data per asset type, over time, and in a paginated details grid.
Part: 3 of 4

## Consumption over time (line chart)

> Returns a daily consumption time series for the selected time window, powering the `consumptionOverTime` line-chart widget on the Cloud Consumption dashboard.\
> \
> By default the response contains three series: `used` (actual daily consumption), `average` (90-day rolling average), and `purchased` (the purchased entitlement baseline). When `by_cloud_provider` is `true`, the single `used` series is replaced by one `used` series per cloud provider (e.g. `AWS`, `GCP`, `AZURE`), while the `average` and `purchased` series are unchanged.\
> \
> The request body extends the shared `DashboardFilters` schema (required time window plus optional `cloud_providers`, `cloud_account_ids`, and `asset_group_ids` filters) with the `by_cloud_provider` flag.

```yaml
security:
- bearerAuth: []
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT token for API authentication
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
  responses:
    BadRequest:
      description: Bad Request — the request body fails validation (missing required fields, wrong type, value out of range, unknown cloud provider, etc).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BadRequestError"
    Unauthorized:
      description: Unauthorized — invalid or missing authentication credentials.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: 'Forbidden — the API key lacks `Cloud Consumption Command Center: View` permission.'
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    NotFound:
      description: Not Found — the tenant isn't eligible for the Cloud Consumption dashboard. This happens when the dashboard is disabled, the tenant has no Cloud Posture or Cloud Runtime Security license, or fewer than seven days of consumption data have been collected.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    TooManyRequests:
      description: Too Many Requests — rate limit exceeded.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalError:
      description: Internal Server Error — an unexpected error occurred on the server.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/platform/cloud-consumption/v1/over-time/":
    post:
      tags:
      - Consumption
      summary: Consumption over time (line chart)
      description: |-
        Returns a daily consumption time series for the selected time window, powering the `consumptionOverTime` line-chart widget on the Cloud Consumption dashboard.

        By default the response contains three series: `used` (actual daily consumption), `average` (90-day rolling average), and `purchased` (the purchased entitlement baseline). When `by_cloud_provider` is `true`, the single `used` series is replaced by one `used` series per cloud provider (e.g. `AWS`, `GCP`, `AZURE`), while the `average` and `purchased` series are unchanged.

        The request body extends the shared `DashboardFilters` schema (required time window plus optional `cloud_providers`, `cloud_account_ids`, and `asset_group_ids` filters) with the `by_cloud_provider` flag.
      operationId: getConsumptionOverTime
      requestBody:
        description: Time window, optional dashboard filters, and the `by_cloud_provider` flag, wrapped in `request_data`.
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required:
              - request_data
              properties:
                request_data:
                  "$ref": "#/components/schemas/OverTimeRequest"
      responses:
        '200':
          description: Over-time line chart data
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/OverTimeResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '429':
          "$ref": "#/components/responses/TooManyRequests"
        '500':
          "$ref": "#/components/responses/InternalError"
```

