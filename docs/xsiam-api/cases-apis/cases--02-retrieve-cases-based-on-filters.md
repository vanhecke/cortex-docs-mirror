# Cases

Path: Cortex XSIAM APIs > Cases APIs > Cases
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cases-apis/cases
Part: 2 of 5
## Retrieve cases based on filters

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> ### Supported Filter Fields & Operators\
> \
> See the Supported Filter Fields & Operators for more details.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/search":
    post:
      summary: Retrieve cases based on filters
      description: |-
        This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering, sorting, and pagination.

        ### Supported Filter Fields & Operators

        See the [Supported Filter Fields & Operators](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#supported-filter-fields-operators) for more details.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: getCases
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - case_id
                            - starred
                            - case_domain
                            - severity
                            - creation_time
                            - last_update_time
                            - modification_time
                            - status_progress
                            - assigned_user
                            - assigned_user_pretty
                            - asset_ids
                            - asset_names
                            - asset_classes
                            - asset_group_ids
                            - asset_categories
                            - asset_regions
                            - asset_providers
                            - asset_accounts
                            - asset_types
                            - asset_cloud_account_names
                            - asset_external_provider_ids
                            - asset_group_names
                            - asset_tags
                            - resolution_timer
                            - resolution_sla
                            description: |-
                              Specifies the field to filter cases by. See the endpoint description for supported operators per field.

                              Note: last_update_time is still accepted for backward compatibility but is deprecated and not recommended for use. Use modification_time instead.

                              Note: `resolution_timer` and `resolution_sla` are only available when the Resolution SLA/Timer feature is enabled for the tenant.
                          operator:
                            type: string
                            enum:
                            - in
                            - nin
                            - gte
                            - lte
                            - eq
                            - contains
                            - not_contains
                            - neq
                            - json_eq
                            - json_neq
                            - gt
                            - lt
                            description: |-
                              Comparison operator. Allowed operators depend on the field:
                              - `in`, `nin`: For `case_id`, `case_domain`, `severity`, `status_progress`, `assigned_user`, `assigned_user_pretty`.
                              - `gte`, `lte`, `eq`, `neq`: For time fields (`creation_time`, `modification_time`, `last_update_time`). Note: `last_update_time` is deprecated; use `modification_time` instead.
                              - `contains`, `not_contains`: For asset fields (`asset_ids`, `asset_names`, `asset_classes`, `asset_group_ids`, `asset_categories`, `asset_regions`, `asset_providers`, `asset_accounts`, `asset_types`, `asset_cloud_account_names`, `asset_external_provider_ids`, `asset_group_names`).
                              - `json_eq`, `json_neq`: For `asset_tags` (use an object value with `key` and `value` properties).
                              - `gt`, `lt`: For resolution SLA/Timer fields (`resolution_timer`, `resolution_sla`). The value is a human-readable duration string such as '1d 23h 1m'.
                          value:
                            description: Value(s) for filtering the cases. For asset_tags filtering with json_eq/json_neq, use an object with key and value properties. For resolution_timer and resolution_sla, provide a duration string such as '1d 23h 1m' and use the gt or lt operator.
                            oneOf:
                            - type: array
                              items:
                                type: integer
                            - type: array
                              items:
                                type: string
                            - type: integer
                            - type: string
                            - type: boolean
                            - type: object
                              properties:
                                key:
                                  type: string
                                  description: Tag key to match (for json_eq/json_neq on asset_tags)
                                value:
                                  type: string
                                  description: Tag value to match (for json_eq/json_neq on asset_tags)
                              required:
                              - key
                              - value
                              description: Key-value pair for asset_tags filtering. Both 'key' and 'value' are required.
                    search_from:
                      type: integer
                      description: Starting index for pagination.
                      default: 0
                    search_to:
                      type: integer
                      description: Ending index for pagination.
                      default: 100
                    sort:
                      type: object
                      properties:
                        field:
                          type: string
                          enum:
                          - case_id
                          - severity
                          - creation_time
                          - modification_time
                          - resolution_timer
                          - resolution_sla
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: Sort order (ascending or descending).
      responses:
        '200':
          description: Successful response with cases
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      TOTAL_COUNT:
                        type: integer
                      FILTER_COUNT:
                        type: integer
                      DATA:
                        type: array
                        items:
                          "$ref": "#/components/schemas/Case"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Cases
components:
  schemas:
    Case:
      type: object
      properties:
        case_id:
          type: integer
          description: Unique identifier for the case
        is_blocked:
          type: boolean
          description: Indicates if the case is blocked due to RBAC restrictions
        case_name:
          type: string
          description: Name of the case
        creation_time:
          type: integer
          format: int64
          description: Timestamp of case creation in epoch milliseconds
        modification_time:
          type: integer
          format: int64
          description: Timestamp of last modification in epoch milliseconds
        status_progress:
          type: string
          description: Current status of the case. Built-in values are 'New', 'In Progress', and 'Resolved'. Additional custom statuses may be configured per tenant and case domain.
        resolve_reason:
          type: string
          nullable: true
          description: Resolution reason when the case is resolved. Null when the case is not resolved. Built-in values include 'Resolved - Known Issue', 'Resolved - Duplicate Case', 'Resolved - False Positive', 'Resolved - Other', 'Resolved - True Positive', 'Resolved - Security Testing'. Additional values such as 'Resolved - Dismissed', 'Resolved - Fixed', and 'Resolved - Risk Accepted' may be available depending on tenant licensing. Custom resolution reasons may also be configured per tenant and case domain.
        severity:
          type: string
          enum:
          - info
          - low
          - medium
          - high
          - critical
          description: Severity level of the case (lowercase)
        description:
          type: string
          nullable: true
          description: Detailed description of the case. May be null if no description is set.
        assigned_user_mail:
          type: string
          nullable: true
          description: Email address of the assigned user. Null if no user is assigned.
        assigned_user_pretty_name:
          type: string
          nullable: true
          description: Display name of the assigned user. Null if no user is assigned.
        issue_count:
          type: integer
          description: Total number of issues in the case
        user_severity:
          type: string
          nullable: true
          enum:
          - low
          - medium
          - high
          - critical
          description: 'User-defined severity override (lowercase). Null if not set. Allowed values: ''low'', ''medium'', ''high'', ''critical''.'
        notes:
          type: string
          nullable: true
          description: Free-text notes associated with the case. Null if not set.
        low_severity_issue_count:
          type: integer
          description: Number of low severity issues
        med_severity_issue_count:
          type: integer
          description: Number of medium severity issues
        high_severity_issue_count:
          type: integer
          description: Number of high severity issues
        critical_severity_issue_count:
          type: integer
          description: Number of critical severity issues
        user_count:
          type: integer
          description: Number of users associated with the case
        host_count:
          type: integer
          description: Number of hosts associated with the case
        resolve_comment:
          type: string
          nullable: true
          description: Free-text comment provided when resolving the case. Null when the case is not resolved or no comment was provided.
        resolved_timestamp:
          type: integer
          format: int64
          nullable: true
          description: Timestamp when the case was resolved in epoch milliseconds
        xdr_url:
          type: string
          description: URL to view the case in the Cortex console
        starred:
          type: boolean
          description: Indicates if the case is starred
        hosts:
          type: array
          nullable: true
          items:
            type: string
          description: List of hosts associated with the case in format 'hostname:endpoint_id'
        users:
          type: array
          nullable: true
          items:
            type: string
          description: List of users associated with the case
        aggregated_score:
          type: integer
          nullable: true
          description: Combined/aggregated score assigned to the case
        wildfire_hits:
          type: integer
          description: Number of WildFire hits
        mitre_tactics_ids_and_names:
          type: array
          nullable: true
          items:
            type: string
          description: List of MITRE ATT&CK tactics IDs and names
        mitre_techniques_ids_and_names:
          type: array
          nullable: true
          items:
            type: string
          description: List of MITRE ATT&CK techniques IDs and names
        issue_categories:
          type: array
          nullable: true
          items:
            type: string
          description: List of issue categories in the case
        tags:
          type: array
          items:
            type: string
          description: List of tags associated with the case
        custom_fields:
          type: object
          nullable: true
          additionalProperties: true
          description: Custom fields for additional metadata
        asset_ids:
          type: array
          nullable: true
          items:
            type: string
          description: List of asset IDs associated with the case
        asset_group_ids:
          type: array
          items:
            type: string
          description: List of asset group IDs associated with the case
        asset_group_names:
          type: array
          items:
            type: string
          description: List of asset group names associated with the case
        assets:
          type: array
          items:
            "$ref": "#/components/schemas/Asset"
          description: List of asset objects associated with the case
        case_domain:
          type: string
          description: Domain associated with the case
        issue_ids:
          type: array
          nullable: true
          items:
            type: integer
          description: List of issue IDs associated with the case
        file_artifact_ids:
          type: object
          description: File artifact IDs associated with the case
          properties:
            DATA:
              type: array
              items:
                type: string
              description: List of file artifact hash IDs
            TOTAL_COUNT:
              type: integer
              description: Total count of file artifacts
        network_artifact_ids:
          type: object
          description: Network artifact IDs associated with the case
          properties:
            DATA:
              type: array
              items:
                type: string
              description: List of network artifact IDs
            TOTAL_COUNT:
              type: integer
              description: Total count of network artifacts
        case_team:
          type: array
          description: Team members assigned to the case.
          items:
            type: object
            properties:
              id:
                type: string
                description: Identifier of the team member (user email or group id).
              member_type:
                type: string
                enum:
                - USER
                - GROUP
                description: Type of the team member.
              team_role:
                type: string
                enum:
                - OWNER
                - MEMBER
                description: Role of the team member.
        access_mode:
          type: string
          enum:
          - CASE_SCOPE
          - TEAM_ONLY
          description: 'Access mode for the case. CASE_SCOPE: standard SBAC. TEAM_ONLY: restrict to case_team members.'
        resolution_timer:
          type: object
          nullable: true
          description: Resolution timer tracking how long the case has been open
        resolution_sla:
          type: object
          nullable: true
          description: Resolution SLA information for the case
    Asset:
      type: object
      description: Asset object associated with a case
      properties:
        asset_id:
          type: string
          description: Unique identifier for the asset
        asset_name:
          type: string
          description: Name of the asset
        asset_type:
          type: string
          description: Type of the asset
        asset_region:
          type: string
          description: Cloud region where the asset is located
        asset_group_ids:
          type: array
          items:
            type: integer
          description: List of asset group IDs
        asset_provider:
          type: string
          description: Cloud provider
        asset_account:
          type: string
          description: Cloud account identifier
        asset_category:
          type: string
          description: Category of the asset
        asset_cloud_account_name:
          type: string
          description: Cloud account name
        asset_external_provider_id:
          type: string
          description: External provider ID for the asset
        asset_tags:
          type: object
          additionalProperties:
            type: string
          description: Key-value tags associated with the asset
        asset_group_names:
          type: array
          items:
            type: string
          description: Names of the asset groups this asset belongs to
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

