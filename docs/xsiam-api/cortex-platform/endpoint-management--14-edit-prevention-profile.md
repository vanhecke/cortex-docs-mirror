# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 14 of 19
## Edit Prevention Profile

> Updates the configuration of an existing prevention profile.\
> \
> **Note:** Default profiles cannot be edited.\
> \
> **Required rules:**\
> - At least one field in `update_data` must be provided: `name`, `description`, `modules`, `targeted_modules`, or `cloud_optimized_modules`\
> - If modules is provided, it must include all modules available for the profile, as returned by the `/public_api/v1/profiles/prevention/get_modules` API. If any modules are missing, the request fails, and the error response identifies the missing modules.\
> - Any field omitted from `update_data` retains its existing value in the profile.\
> - Do not provide an empty map ({}) for modules. Omit the field if no module configuration changes are required.\
> \
> **Required role**: Any role with the **Agent Profiles** set to **View/ Edit** (`profiles_action`).\
> \
> **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

```yaml
paths:
  "/public_api/v1/profiles/prevention/edit":
    post:
      summary: Edit Prevention Profile
      description: |-
        Updates the configuration of an existing prevention profile.

        **Note:** Default profiles cannot be edited.

        **Required rules:**
        - At least one field in `update_data` must be provided: `name`, `description`, `modules`, `targeted_modules`, or `cloud_optimized_modules`
        - If modules is provided, it must include all modules available for the profile, as returned by the `/public_api/v1/profiles/prevention/get_modules` API. If any modules are missing, the request fails, and the error response identifies the missing modules.
        - Any field omitted from `update_data` retains its existing value in the profile.
        - Do not provide an empty map ({}) for modules. Omit the field if no module configuration changes are required.

        **Required role**: Any role with the **Agent Profiles** set to **View/ Edit** (`profiles_action`).

        **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.
      operationId: edit_prevention_profile
      tags:
      - Endpoint Management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  "$ref": "#/components/schemas/EditProfileRequest"
      responses:
        '200':
          description: The profile was updated.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: boolean
        '400':
          description: Bad Request. Invalid Input.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '401':
          description: Unauthorized access.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '402':
          description: License error
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: Contains the license error response details returned by the API. For example, `<license name>` license is required for this API
                    properties:
                      err_code:
                        type: integer
                        description: The error code identifying the specific error.
                      err_msg:
                        type: string
                        description: Human-readable message describing the error.
components:
  schemas:
    EditProfileRequest:
      type: object
      required:
      - profile_id
      - update_data
      properties:
        profile_id:
          type: integer
          description: The unique identifier of the profile to update.
        update_data:
          type: object
          description: At least one field must be provided.
          properties:
            name:
              type: string
              minLength: 1
              maxLength: 600
              description: Profile name.
            description:
              type: string
              description: Profile description.
            modules:
              allOf:
              - "$ref": "#/components/schemas/ModuleMap"
              description: Standard module settings. Must be complete when sent.
            targeted_modules:
              allOf:
              - "$ref": "#/components/schemas/ModuleMap"
              description: Targeted module settings. Must be complete when sent.
            cloud_optimized_modules:
              allOf:
              - "$ref": "#/components/schemas/ModuleMap"
              description: Cloud-Optimized module settings. Must be complete when sent.
    ModuleMap:
      type: object
      description: 'Module settings keyed by module ID. Each value must match that module''s `schema` from `get_modules`.

        '
      additionalProperties:
        type: object
    ErrorReply:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Additional context or specific reason for the error.
            err_extra:
              type: string
              description: The specific reason.
              nullable: true
```

## Edit prevention policy rules

> Updates one or more prevention policy rules. Each item in `edit_requests` specifies a rule by its 32-character hexadecimal UUID and includes the fields to modify. Only explicitly provided (non-null) fields are updated; all others remain unchanged.\
> \
> **Constraints**\
> - The default (catch-all) rule (`is_any = true`) cannot be modified for `name`, `description`, or `target_filter`.\
> - Profile IDs must exist, correspond to the correct profile type (exploit, malware, restrictions, agent_settings, or exceptions), and match the OS platform of the target rule.\
> - Updates are applied atomically. If the policy has been modified since it was last retrieved, the request fails with a `409 Conflict` error due to stale data.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/policies/prevention/edit":
    post:
      summary: Edit prevention policy rules
      description: |-
        Updates one or more prevention policy rules. Each item in `edit_requests` specifies a rule by its 32-character hexadecimal UUID and includes the fields to modify. Only explicitly provided (non-null) fields are updated; all others remain unchanged.

        **Constraints**
        - The default (catch-all) rule (`is_any = true`) cannot be modified for `name`, `description`, or `target_filter`.
        - Profile IDs must exist, correspond to the correct profile type (exploit, malware, restrictions, agent_settings, or exceptions), and match the OS platform of the target rule.
        - Updates are applied atomically. If the policy has been modified since it was last retrieved, the request fails with a `409 Conflict` error due to stale data.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: editPreventionPolicy
      tags:
      - Endpoint Management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/EditPreventionPolicyRequest"
      responses:
        '200':
          description: All requested edits were applied successfully.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/SuccessResponse"
        '400':
          description: |
            Bad request. Possible causes include:
            - Missing required parameters (for example, `edit_requests` or `id`).
            - Invalid field values (for example, incorrect type or empty string).
            - Invalid `target_filter` structure.
            - Unsupported filter field.
            - Invalid operator for the specified filter field.
            - Invalid value for the specified filter field.
            - Attempt to modify metadata or `target_filter` of the default (catch-all) rule.
            - Profile type does not match the expected type for the slot.
            - Profile OS does not match the rule's platform.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '404':
          description: 'A referenced rule ID or profile ID was not found.

            '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '409':
          description: 'Stale data conflict. The policy was modified by another actor since it was last read. Retry the operation.

            '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: 'Internal server error. The policy update failed for an unexpected reason, or the saved policy failed internal validation.

            '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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
    SuccessResponse:
      type: object
      properties:
        reply:
          type: boolean
          description: Always `true` on success.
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

