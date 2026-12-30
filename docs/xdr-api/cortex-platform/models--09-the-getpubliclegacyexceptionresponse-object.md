# Models

Path: Cortex XDR 6.x APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/cortex-platform/models
Part: 9 of 10
## The GetPublicLegacyExceptionResponse object

```yaml
components:
  schemas:
    GetPublicLegacyExceptionResponse:
      type: object
      title: Get Legacy Exception Response
      description: A legacy exception record as returned by the fetch API.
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

## The GetProfilesResponse object

```yaml
components:
  schemas:
    GetProfilesResponse:
      title: GetProfilesResponse
      type: object
      description: Successful response envelope
      properties:
        reply:
          type: array
          description: List of matching profile objects.
          items:
            "$ref": "#/components/schemas/ProfileObject"
    ProfileObject:
      title: ProfileObject
      type: object
      description: |-
        A single endpoint security profile.

        **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
      properties:
        id:
          type: integer
          format: int64
          description: Internal numeric profile ID
        uuid:
          type: string
          description: Globally unique profile identifier (UUID v4)
        name:
          type: string
          description: Human-readable profile name.
        type:
          type: string
          description: Target operating system
          enum:
          - AGENT_OS_WINDOWS
          - AGENT_OS_MAC
          - AGENT_OS_LINUX
          - AGENT_OS_ANDROID
          - AGENT_OS_IOS
          - AGENT_OS_CAAS_LINUX
          - AGENT_OS_SERVERLESS
        is_default:
          type: boolean
          description: Whether this is the system-managed default profile for its type and OS
        is_global:
          type: boolean
          description: Whether this profile is a global (cross-tenant) profile
        is_disabled:
          type: boolean
          description: Whether this profile is currently disabled
        associated_targets:
          type: array
          description: |
            Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings.
            `null` when the profile is not referenced by any policy rule.
          items:
            type: string
            nullable: true
        usage_count:
          type: integer
          description: Number of policy rules that reference this profile
          format: int32
          nullable: true
        description:
          type: string
          description: Optional free-text description of the profile
          nullable: true
        created_by:
          type: string
          description: Internal identifier (email or system name) of the creator
          nullable: true
        created_by_pretty:
          type: string
          description: Display name of the creator
          nullable: true
        creation_time:
          type: integer
          format: int64
          description: Profile creation timestamp in Unix epoch milliseconds
          nullable: true
        modified_by:
          type: string
          description: Internal identifier of the last modifier
          nullable: true
        modified_by_pretty:
          type: string
          description: Display name of the last modifier
          nullable: true
        modification_time:
          type: integer
          format: int64
          description: Last modification timestamp in Unix epoch milliseconds
          nullable: true
        modules:
          type: object
          description: "JSON object containing the profile's security module configuration.\nThe schema varies by `type` and `platform`. Common top-level keys\nare module names (for example, `malware`, `exploit`, `agent_settings`), \neach containing mode and sub-option settings.\n"
          nullable: true
```

## The ProfileObject object

```yaml
components:
  schemas:
    ProfileObject:
      title: ProfileObject
      type: object
      description: |-
        A single endpoint security profile.

        **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
      properties:
        id:
          type: integer
          format: int64
          description: Internal numeric profile ID
        uuid:
          type: string
          description: Globally unique profile identifier (UUID v4)
        name:
          type: string
          description: Human-readable profile name.
        type:
          type: string
          description: Target operating system
          enum:
          - AGENT_OS_WINDOWS
          - AGENT_OS_MAC
          - AGENT_OS_LINUX
          - AGENT_OS_ANDROID
          - AGENT_OS_IOS
          - AGENT_OS_CAAS_LINUX
          - AGENT_OS_SERVERLESS
        is_default:
          type: boolean
          description: Whether this is the system-managed default profile for its type and OS
        is_global:
          type: boolean
          description: Whether this profile is a global (cross-tenant) profile
        is_disabled:
          type: boolean
          description: Whether this profile is currently disabled
        associated_targets:
          type: array
          description: |
            Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings.
            `null` when the profile is not referenced by any policy rule.
          items:
            type: string
            nullable: true
        usage_count:
          type: integer
          description: Number of policy rules that reference this profile
          format: int32
          nullable: true
        description:
          type: string
          description: Optional free-text description of the profile
          nullable: true
        created_by:
          type: string
          description: Internal identifier (email or system name) of the creator
          nullable: true
        created_by_pretty:
          type: string
          description: Display name of the creator
          nullable: true
        creation_time:
          type: integer
          format: int64
          description: Profile creation timestamp in Unix epoch milliseconds
          nullable: true
        modified_by:
          type: string
          description: Internal identifier of the last modifier
          nullable: true
        modified_by_pretty:
          type: string
          description: Display name of the last modifier
          nullable: true
        modification_time:
          type: integer
          format: int64
          description: Last modification timestamp in Unix epoch milliseconds
          nullable: true
        modules:
          type: object
          description: "JSON object containing the profile's security module configuration.\nThe schema varies by `type` and `platform`. Common top-level keys\nare module names (for example, `malware`, `exploit`, `agent_settings`), \neach containing mode and sub-option settings.\n"
          nullable: true
```

## The ProfileType object

```yaml
components:
  schemas:
    ProfileType:
      type: string
      description: The profile type.
      enum:
      - Exploit
      - Malware
      - Restrictions
      - Agent Settings
```

## The Platform object

```yaml
components:
  schemas:
    Platform:
      type: string
      description: The operating system platform to which the profile applies.
      enum:
      - windows
      - linux
      - macos
      - android
      - ios
      - caas
```

## The AgentType object

```yaml
components:
  schemas:
    AgentType:
      type: string
      description: "Optional. When provided, returns only modules supported by that agent type.\n\n- `standard`: Returns the full-featured modules supported by the agent.\n- `targeted`: Returns the modules supported by the Targeted agent type\n- `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only).\n \nNote: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.\n"
      enum:
      - targeted
      - cloud_optimized
      - standard
```

## The ModuleMap object

```yaml
components:
  schemas:
    ModuleMap:
      type: object
      description: 'Module settings keyed by module ID. Each value must match that module''s `schema` from `get_modules`.

        '
      additionalProperties:
        type: object
```

## The GetModulesRequest object

```yaml
components:
  schemas:
    GetModulesRequest:
      type: object
      required:
      - profile_type
      - platform
      properties:
        profile_type:
          "$ref": "#/components/schemas/ProfileType"
        platform:
          "$ref": "#/components/schemas/Platform"
        agent_type:
          "$ref": "#/components/schemas/AgentType"
    ProfileType:
      type: string
      description: The profile type.
      enum:
      - Exploit
      - Malware
      - Restrictions
      - Agent Settings
    Platform:
      type: string
      description: The operating system platform to which the profile applies.
      enum:
      - windows
      - linux
      - macos
      - android
      - ios
      - caas
    AgentType:
      type: string
      description: "Optional. When provided, returns only modules supported by that agent type.\n\n- `standard`: Returns the full-featured modules supported by the agent.\n- `targeted`: Returns the modules supported by the Targeted agent type\n- `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only).\n \nNote: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.\n"
      enum:
      - targeted
      - cloud_optimized
      - standard
```

## The PublicModule object

```yaml
components:
  schemas:
    PublicModule:
      type: object
      properties:
        id:
          type: string
          description: Module ID, used as the key in the module maps on add / edit.
        profile_type:
          type: string
          description: The profile type this module belongs to.
        platform:
          type: string
          description: The platform this module is available on.
        pretty_name:
          type: string
          description: Human-readable display name for the module.
        agent_type:
          type: string
          enum:
          - standard
          - targeted
          - cloud_optimized
          description: |
            The agent type this module entry belongs to. `standard` when no `agent_type`
            was sent in the request.
        schema:
          type: object
          description: JSON schema that the module's settings must match. Defines properties, constraints, and requirements.
          additionalProperties: false
```

## The AddProfileRequest object

```yaml
components:
  schemas:
    AddProfileRequest:
      type: object
      required:
      - name
      - profile_type
      - platform
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 600
          description: Profile name. Must be unique for the platform and profile type.
        profile_type:
          "$ref": "#/components/schemas/ProfileType"
        platform:
          "$ref": "#/components/schemas/Platform"
        description:
          type: string
          description: Optional profile description.
        modules:
          description: |
            Optional. Standard module settings. Must be complete when sent.
            If omitted, the tenant's default standard settings are used.
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
        targeted_modules:
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
          description: Targeted module settings. Must be complete when sent.
        cloud_optimized_modules:
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
          description: Cloud-optimized module settings. Must be complete when sent.
    ProfileType:
      type: string
      description: The profile type.
      enum:
      - Exploit
      - Malware
      - Restrictions
      - Agent Settings
    Platform:
      type: string
      description: The operating system platform to which the profile applies.
      enum:
      - windows
      - linux
      - macos
      - android
      - ios
      - caas
    ModuleMap:
      type: object
      description: 'Module settings keyed by module ID. Each value must match that module''s `schema` from `get_modules`.

        '
      additionalProperties:
        type: object
```

## The EditProfileRequest object

```yaml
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
              description: Cloud-optimized module settings. Must be complete when sent.
    ModuleMap:
      type: object
      description: 'Module settings keyed by module ID. Each value must match that module''s `schema` from `get_modules`.

        '
      additionalProperties:
        type: object
```

## The ErrorReply object

```yaml
components:
  schemas:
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

## The BadRequestErrorResponse object

```yaml
components:
  schemas:
    BadRequestErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

## The ConflictErrorResponse object

```yaml
components:
  schemas:
    ConflictErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

