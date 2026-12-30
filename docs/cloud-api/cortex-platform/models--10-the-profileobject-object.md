# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 10 of 11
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
              description: The error code indicating the type of error encountered.
            err_msg:
              type: string
              description: Additional context or specific reason for the error.
            err_extra:
              type: string
              description: Provides specific details about the error.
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

## The BaseResponse object

```yaml
components:
  schemas:
    BaseResponse:
      type: object
      description: Response returned when a configuration update succeeds. A `200` status indicates success.
      properties:
        reply:
          type: object
          nullable: true
          description: Always `null` for configuration update operations.
```

## The ContentManagementResponse object

```yaml
components:
  schemas:
    ContentManagementResponse:
      type: object
      description: Current content management configuration settings.
      properties:
        reply:
          type: object
          properties:
            enable_bandwidth_control:
              type: boolean
              description: Indicates whether bandwidth control is currently enabled for agent network consumption during content updates and package downloads.
            bandwidth_in_mbps:
              type: integer
              description: The current maximum bandwidth in Mbps allocated for content downloads.
            enable_minor_content_version_updates:
              type: boolean
              description: Indicates whether automatic minor content updates between major content releases are enabled.
```

## The SetContentManagementRequest object

```yaml
components:
  schemas:
    SetContentManagementRequest:
      type: object
      description: Request payload for updating agent content management settings.
      properties:
        request_data:
          type: object
          required:
          - enable_bandwidth_control
          - bandwidth_in_mbps
          - enable_minor_content_version_updates
          properties:
            enable_bandwidth_control:
              type: boolean
              description: Enables bandwidth control for the agent network consumption during content updates and package downloads.
            bandwidth_in_mbps:
              type: integer
              minimum: 20
              maximum: 10000
              description: Defines the maximum bandwidth allocated for agent content downloads in megabits per second (Mbps). Must be between 20 and 10000 Mbps.
            enable_minor_content_version_updates:
              type: boolean
              description: Enables delivery of minor content updates between major content releases. When `true`, the agents receive more frequent content updates to improve their ability to protect against emerging threats. When `false`, agents receive updates only during major content releases.
          additionalProperties: false
```

## The AgentStatusResponse object

```yaml
components:
  schemas:
    AgentStatusResponse:
      type: object
      description: Current agent status timeout configuration.
      properties:
        reply:
          type: object
          properties:
            license_revocation_after_lost_connection:
              type: integer
              description: Indicates the current number of days after which the license is revoked when an agent loses connection to Cortex.
            agent_deletion_retention:
              type: integer
              description: Indicates the number of days to retain agent data before deletion from the Cortex database after loss of connection.
```

## The SetAgentStatusRequest object

```yaml
components:
  schemas:
    SetAgentStatusRequest:
      type: object
      description: Request payload for updating agent status timeout configuration.
      properties:
        request_data:
          type: object
          required:
          - license_revocation_after_lost_connection
          - agent_deletion_retention
          properties:
            license_revocation_after_lost_connection:
              type: integer
              minimum: 2
              maximum: 60
              description: Number of days after which the license is revoked when an agent loses connection to Cortex. Day one is counted as the first 24 hours with no connection.
              default: 30
            agent_deletion_retention:
              type: integer
              minimum: 3
              maximum: 360
              description: Number of days to retain agent data before deletion from the Cortex database after loss of connection. Ensure that this value is greater than the `license_revocation_after_lost_connection` period. Day one is counted as the first 24 hours with no connection.
              default: 180
```

## The AgentAutoUpgradeResponse object

```yaml
components:
  schemas:
    AgentAutoUpgradeResponse:
      type: object
      description: Current agent auto-upgrade configuration.
      properties:
        reply:
          type: object
          properties:
            amount_of_parallel_upgrades:
              type: integer
              description: The current maximum number of agents that can be upgraded simultaneously.
```

## The SetAgentAutoUpgradeRequest object

```yaml
components:
  schemas:
    SetAgentAutoUpgradeRequest:
      type: object
      description: Request payload for updating agent auto-upgrade configuration.
      properties:
        request_data:
          type: object
          required:
          - amount_of_parallel_upgrades
          properties:
            amount_of_parallel_upgrades:
              type: integer
              minimum: 1
              maximum: 2000
              description: Specify the desired maximum number of agents to upgrade simultaneously.
```

## The WildfireAnalysisResponse object

```yaml
components:
  schemas:
    WildfireAnalysisResponse:
      type: object
      description: Current WildFire analysis configuration.
      properties:
        reply:
          type: object
          properties:
            enable_wildfire_analysis_scoring_for_benign_verdicts:
              type: boolean
              description: Indicates whether WildFire analysis scoring is currently applied to files that received a benign verdict.
```

## The SetWildfireAnalysisRequest object

```yaml
components:
  schemas:
    SetWildfireAnalysisRequest:
      type: object
      description: Request payload for updating WildFire analysis configuration.
      properties:
        request_data:
          type: object
          required:
          - enable_wildfire_analysis_scoring_for_benign_verdicts
          properties:
            enable_wildfire_analysis_scoring_for_benign_verdicts:
              type: boolean
              description: Set to `true` to enable WildFire analysis scoring for files that received a benign verdict.
          additionalProperties: false
```

## The InformativeBTPIssuesResponse object

```yaml
components:
  schemas:
    InformativeBTPIssuesResponse:
      type: object
      description: Current informative BTP issues display configuration.
      properties:
        reply:
          type: object
          properties:
            display_unique_and_informative_btp_rules:
              type: boolean
              description: Indicates whether unique and informative Behavioral Threat Protection (BTP) rules are currently displayed in the console.
```

## The SetInformativeBTPIssuesRequest object

```yaml
components:
  schemas:
    SetInformativeBTPIssuesRequest:
      type: object
      description: Request payload for updating informative BTP issues display configuration.
      properties:
        request_data:
          type: object
          required:
          - display_unique_and_informative_btp_rules
          properties:
            display_unique_and_informative_btp_rules:
              type: boolean
              description: Set to `true` to display unique and informative Behavioral Threat Protection (BTP) rules in the console.
```

## The LogCollectionResponse object

```yaml
components:
  schemas:
    LogCollectionResponse:
      type: object
      description: Current Cortex XDR log collection configuration.
      properties:
        reply:
          type: object
          properties:
            allow_logs_collection:
              type: boolean
              description: Indicates whether agents are currently allowed to collect and send diagnostic logs.
```

