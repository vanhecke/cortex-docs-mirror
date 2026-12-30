# Models

Path: Cortex XSIAM APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/models
Part: 2 of 10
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

        See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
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

## The PreventionPolicyEditParameters object

```yaml
components:
  schemas:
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

        See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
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

## The TargetFilter object

```yaml
components:
  schemas:
    TargetFilter:
      type: object
      description: |
        Defines which endpoints the policy rule targets. The filter is a structured condition tree with a single root connector (`AND` or `OR`).

        See the [Target Filter Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#target-filter-fields) table for allowed filter fields.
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

## The PolicyAndFilter object

```yaml
components:
  schemas:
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
```

## The PolicyOrFilter object

```yaml
components:
  schemas:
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
```

## The SearchCondition object

```yaml
components:
  schemas:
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
```

## The SuccessResponse object

```yaml
components:
  schemas:
    SuccessResponse:
      type: object
      properties:
        reply:
          type: boolean
          description: Always `true` on success.
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP-aligned error code.
            err_msg:
              type: string
              description: Human-readable error message.
            err_extra:
              description: 'Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.

                '
              oneOf:
              - type: string
              - type: object
                additionalProperties: true
```

## The reply object

```yaml
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## The violation object

```yaml
components:
  schemas:
    violation:
      type: object
      title: violation
      properties:
        hostname:
          type: string
        username:
          type: string
        ip:
          type: string
        timestamp:
          type: integer
        violation_id:
          type: integer
        type:
          type: string
        vendor_id:
          type: string
        vendor:
          type: string
        product_id:
          type: string
        product:
          type: string
        serial:
          type: string
        endpoint_id:
          type: string
```

