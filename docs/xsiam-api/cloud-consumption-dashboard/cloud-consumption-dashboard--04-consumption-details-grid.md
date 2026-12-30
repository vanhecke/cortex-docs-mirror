# Cloud Consumption Dashboard

Path: Cortex XSIAM APIs > Cloud Consumption Dashboard
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-consumption-dashboard/cloud-consumption-dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-consumption-dashboard/cloud-consumption-dashboard
Applies to: Cortex XSIAM, Cortex Cloud
Summary: Retrieve workload consumption data per asset type, over time, and in a paginated details grid.
Part: 4 of 4

## Consumption details grid

> Returns detailed per-cloud-account consumption rows — one row per (cloud account, snapshot day) combination, with the workload count for every asset type. This powers the `consumptionDetails` grid widget on the Cloud Consumption dashboard.\
> \
> The request body extends the shared `DashboardFilters` schema (required time window plus optional `cloud_providers`, `cloud_account_ids`, and `asset_group_ids` filters) with pagination (`offset` / `limit`, where `limit` is at most 500) and an optional single-column `sort` specification. The response includes total row counts so clients can build paginators.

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
  "/platform/cloud-consumption/v1/details/":
    post:
      tags:
      - Consumption
      summary: Consumption details grid
      description: |-
        Returns detailed per-cloud-account consumption rows — one row per (cloud account, snapshot day) combination, with the workload count for every asset type. This powers the `consumptionDetails` grid widget on the Cloud Consumption dashboard.

        The request body extends the shared `DashboardFilters` schema (required time window plus optional `cloud_providers`, `cloud_account_ids`, and `asset_group_ids` filters) with pagination (`offset` / `limit`, where `limit` is at most 500) and an optional single-column `sort` specification. The response includes total row counts so clients can build paginators.
      operationId: getConsumptionDetails
      requestBody:
        description: Time window, optional dashboard filters, pagination, and sort, wrapped in `request_data`.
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
                  "$ref": "#/components/schemas/DetailsRequest"
      responses:
        '200':
          description: Paginated details rows
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DetailsResponse"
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
