# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 8 of 11
## The GetPublicLegacyExceptionResponse object

```yaml
components:
  schemas:
    GetPublicLegacyExceptionResponse:
      type: object
      description: A legacy exception record as returned by the fetch API.
      title: Get Legacy Exception Response
      properties:
        reply:
          type: object
          properties:
            DATA:
              type: array
              items:
                type: object
                properties:
                  id:
                    type: string
                    description: Unique identifier of the legacy exception rule.
                  rule_name:
                    type: string
                    description: Name of the legacy exception rule.
                  platform:
                    type: string
                    description: Target platform for the exception rule.
                  conditions:
                    type: string
                    description: Human-readable string representation of the exception conditions. This is a display string only.
                  module:
                    type: integer
                    description: Numeric ID of the protection module this exception applies to.
                  module_name:
                    type: string
                    description: Name of the protection module.
                  description:
                    type: string
                    description: Optional description of the exception rule.
                  generating_alert_id:
                    type: string
                    description: ID of the alert that generated this exception, if applicable.
                    nullable: true
                  created_by:
                    type: string
                    description: 'Name of the user or API Key that created the legacy exception rule. **Note**: API-created exception rules show as "Public API - <key_id>".'
                  modification_time:
                    type: integer
                    description: Unix timestamp in milliseconds of the last modification.
                  user_email:
                    type: string
                    description: 'Email of the user who created the exception. **Note**: API-created exceptions show `n/a`.'
                  status:
                    type: string
                    description: Indicates the current status of the rule.
                  profile_ids:
                    type: array
                    description: List of prevention profile IDs this exception is scoped to. Empty array `[]` indicates a GLOBAL scope exception.
                    items:
                      type: integer
                  associated_targets:
                    type: array
                    description: Describes the endpoint targeting scope of the exception.
                    items:
                      type: string
                  is_in_user_scope:
                    type: boolean
                    description: Whether the exception is within the current user's RBAC scope.
            FILTER_COUNT:
              type: integer
              description: The number of rules returned in the current response after applying filters.
            TOTAL_COUNT:
              type: integer
              description: The total number of rules available that match the filter criteria, regardless of pagination.
```

## The GetProfilesRequestData object

```yaml
components:
  schemas:
    GetProfilesRequestData:
      title: GetProfilesRequestData
      type: object
      description: Parameters for the `get_profiles` call
      required:
      - type
      properties:
        type:
          type: string
          enum:
          - prevention
          - extension
          description: |
            The category of profiles to retrieve.
            - `prevention` – standard endpoint prevention profiles managed by
              `ProfilesService` (malware, exploit, restrictions, agent-settings,
              exceptions, etc.)
            - `extension` – device-control and host-firewall profiles managed by
              `DeviceControlProfilesService`
        profile_ids:
          type: array
          description: |
            Optional list of profile IDs to filter by.
            When omitted or `null`, all profiles of the requested type are returned.
            When provided, only profiles whose `id` is in this list are returned.
            Must be a JSON array; passing a non-array value yields HTTP 400.
          items:
            type: integer
            format: int64
            nullable: true
```

## The EditPreventionPolicyRequest object

```yaml
components:
  schemas:
    EditPreventionPolicyRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          "$ref": "#/components/schemas/EditPreventionPolicyRequestData"
    EditPreventionPolicyRequestData:
      type: object
      required:
      - edit_requests
      properties:
        edit_requests:
          type: array
          minItems: 1
          description: 'List of policy rule edits to apply. All edits are validated before any change is persisted.

            '
          items:
            "$ref": "#/components/schemas/PreventionPolicyEditParameters"
    PreventionPolicyEditParameters:
      type: object
      required:
      - id
      properties:
        id:
          type: string
          minLength: 32
          maxLength: 32
          pattern: "^[0-9a-fA-F]{32}$"
          description: '32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.

            '
        name:
          type: string
          minLength: 1
          nullable: true
          description: 'New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.

            '
        description:
          type: string
          nullable: true
          description: 'New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.

            '
        target_filter:
          type: object
          nullable: true
          description: 'Replaces the rule''s target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.

            '
          allOf:
          - "$ref": "#/components/schemas/TargetFilter"
        exploit_id:
          type: integer
          nullable: true
          description: 'ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule''s OS platform.

            '
        malware_id:
          type: integer
          nullable: true
          description: 'ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule''s OS platform.

            '
        restrictions_id:
          type: integer
          nullable: true
          description: 'ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule''s OS platform.

            '
        agent_settings_id:
          type: integer
          nullable: true
          description: 'ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule''s OS platform.

            '
        exceptions_id:
          type: integer
          nullable: true
          description: 'ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule''s OS platform.

            '
    TargetFilter:
      type: object
      description: |
        Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`).

        See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
      properties:
        filterData:
          type: object
          description: 'Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

            '
          oneOf:
          - "$ref": "#/components/schemas/PolicyAndFilter"
          - "$ref": "#/components/schemas/PolicyOrFilter"
    PolicyAndFilter:
      type: object
      required:
      - AND
      properties:
        AND:
          type: array
          minItems: 1
          description: List of search condition objects (all must match).
          items:
            "$ref": "#/components/schemas/SearchCondition"
    SearchCondition:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          description: 'The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.

            '
        operator:
          type: string
          description: |
            Comparison operator. Valid operators depend on the field:
            - `agent_type`: `EQ`, `NEQ`
            - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ`
            - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`)
            - `tags`: string or list operators
        value:
          description: |
            The value to compare against. Type depends on the field:
            - `agent_type`: string (AgentType enum value)
            - `group_id`: string (group name)
            - `hostname`, `os_description`: string
            - `tags`: string or array of strings
          oneOf:
          - type: string
          - type: array
            items:
              type: string
    PolicyOrFilter:
      type: object
      required:
      - OR
      properties:
        OR:
          type: array
          minItems: 2
          description: 'List of AND-groups (at least two). The rule matches if any group matches.

            '
          items:
            "$ref": "#/components/schemas/PolicyAndFilter"
```

## The EditPreventionPolicyRequestData object

```yaml
components:
  schemas:
    EditPreventionPolicyRequestData:
      type: object
      required:
      - edit_requests
      properties:
        edit_requests:
          type: array
          minItems: 1
          description: 'List of policy rule edits to apply. All edits are validated before any change is persisted.

            '
          items:
            "$ref": "#/components/schemas/PreventionPolicyEditParameters"
    PreventionPolicyEditParameters:
      type: object
      required:
      - id
      properties:
        id:
          type: string
          minLength: 32
          maxLength: 32
          pattern: "^[0-9a-fA-F]{32}$"
          description: '32-character hexadecimal UUID of the prevention policy rule to edit. Must be an existing rule ID.

            '
        name:
          type: string
          minLength: 1
          nullable: true
          description: 'New display name for the rule. Must be a non-empty string. Cannot be set on the default (catch-all) rule.

            '
        description:
          type: string
          nullable: true
          description: 'New description for the rule. Must be a string (may be empty only if the field is omitted entirely; an explicit empty string is rejected). Cannot be set on the default rule.

            '
        target_filter:
          type: object
          nullable: true
          description: 'Replaces the rule''s target filter. Must be a valid filter object (see `TargetFilter`). Cannot be set on the default rule. The locked portion of the existing filter is preserved automatically.

            '
          allOf:
          - "$ref": "#/components/schemas/TargetFilter"
        exploit_id:
          type: integer
          nullable: true
          description: 'ID of the **Exploit** profile to assign to this rule. The profile must exist, be of type `EXPLOIT`, and match the rule''s OS platform.

            '
        malware_id:
          type: integer
          nullable: true
          description: 'ID of the **Malware** profile to assign to this rule. The profile must exist, be of type `MALWARE`, and match the rule''s OS platform.

            '
        restrictions_id:
          type: integer
          nullable: true
          description: 'ID of the **Restrictions** profile to assign to this rule. The profile must exist, be of type `RESTRICTIONS`, and match the rule''s OS platform.

            '
        agent_settings_id:
          type: integer
          nullable: true
          description: 'ID of the **Agent Settings** profile to assign to this rule. The profile must exist, be of type `AGENT_SETTINGS`, and match the rule''s OS platform.

            '
        exceptions_id:
          type: integer
          nullable: true
          description: 'ID of the **Exceptions** profile to assign to this rule. The profile must exist, be of type `EXCEPTIONS`, and match the rule''s OS platform.

            '
    TargetFilter:
      type: object
      description: |
        Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`).

        See the [Target Filter Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/cortex-cloud-platform-papi-tables#target-filter-fields) table for allowed filter fields.
      properties:
        filterData:
          type: object
          description: 'Root of the condition tree. Must contain exactly one key: either `AND` or `OR`.

            '
          oneOf:
          - "$ref": "#/components/schemas/PolicyAndFilter"
          - "$ref": "#/components/schemas/PolicyOrFilter"
    PolicyAndFilter:
      type: object
      required:
      - AND
      properties:
        AND:
          type: array
          minItems: 1
          description: List of search condition objects (all must match).
          items:
            "$ref": "#/components/schemas/SearchCondition"
    SearchCondition:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          description: 'The endpoint attribute to filter on. Must be one of: `agent_type`, `group_id`, `hostname`, `os_description`, `tags`.

            '
        operator:
          type: string
          description: |
            Comparison operator. Valid operators depend on the field:
            - `agent_type`: `EQ`, `NEQ`
            - `group_id`: `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ`
            - `hostname`, `os_description`: string operators (e.g. `EQ`, `NEQ`, `CONTAINS`)
            - `tags`: string or list operators
        value:
          description: |
            The value to compare against. Type depends on the field:
            - `agent_type`: string (AgentType enum value)
            - `group_id`: string (group name)
            - `hostname`, `os_description`: string
            - `tags`: string or array of strings
          oneOf:
          - type: string
          - type: array
            items:
              type: string
    PolicyOrFilter:
      type: object
      required:
      - OR
      properties:
        OR:
          type: array
          minItems: 2
          description: 'List of AND-groups (at least two). The rule matches if any group matches.

            '
          items:
            "$ref": "#/components/schemas/PolicyAndFilter"
```

