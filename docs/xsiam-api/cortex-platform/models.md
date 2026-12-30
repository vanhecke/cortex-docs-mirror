# Models

Path: Cortex XSIAM APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/models
API version: Cortex XSIAM 3.6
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


## Parts

- [Part 2](models--02-the-editpreventionpolicyrequestdata-object.md)
- [Part 3](models--03-the-getattacksurfacerulesrequest-object.md)
- [Part 4](models--04-the-normalizedfields-object.md)
- [Part 5](models--05-the-createinstallerdistributionrequest-object.md)
- [Part 6](models--06-the-andfilter-object.md)
- [Part 7](models--07-the-genericassetgroupsresponse-object.md)
- [Part 8](models--08-the-update-group-id-body-object.md)
- [Part 9](models--09-the-getpubliclegacyexceptionresponse-object.md)
- [Part 10](models--10-the-baseresponse-object.md)
