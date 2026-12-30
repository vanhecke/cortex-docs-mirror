# Models

Path: Cortex XSIAM APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/models
Part: 10 of 10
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

## The SetLogCollectionRequest object

```yaml
components:
  schemas:
    SetLogCollectionRequest:
      type: object
      description: Request payload for updating Cortex XDR log collection configuration.
      properties:
        request_data:
          type: object
          required:
          - allow_logs_collection
          properties:
            allow_logs_collection:
              type: boolean
              description: Set to `true` to allow agents to collect and send diagnostic logs.
          additionalProperties: false
```

## The ActionCenterExpirationResponse object

```yaml
components:
  schemas:
    ActionCenterExpirationResponse:
      type: object
      description: Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
      properties:
        reply:
          type: object
          additionalProperties:
            type: integer
            description: The current expiration in days for the action type.
```

## The SetActionCenterExpirationRequest object

```yaml
components:
  schemas:
    SetActionCenterExpirationRequest:
      type: object
      description: Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
      properties:
        request_data:
          type: object
          additionalProperties:
            type: integer
            minimum: 1
            maximum: 30
            description: The expiration in days for the action type. Must be between 1 and 30.
          minProperties: 1
```

## The CriticalEnvironmentVersionsResponse object

```yaml
components:
  schemas:
    CriticalEnvironmentVersionsResponse:
      type: object
      description: Current critical environment versions configuration.
      properties:
        reply:
          type: object
          properties:
            enabled_critical_environment_versions:
              type: boolean
              description: Indicates whether version enforcement is currently enabled for agents in critical environments.
```

## The SetCriticalEnvironmentVersionsRequest object

```yaml
components:
  schemas:
    SetCriticalEnvironmentVersionsRequest:
      type: object
      description: Request payload for updating critical environment versions configuration.
      properties:
        request_data:
          type: object
          required:
          - enabled_critical_environment_versions
          properties:
            enabled_critical_environment_versions:
              type: boolean
              description: Set to `true` to enable version enforcement for agents in critical environments.
          additionalProperties: false
```

## The AdvancedAnalysisResponse object

```yaml
components:
  schemas:
    AdvancedAnalysisResponse:
      type: object
      description: Current advanced analysis configuration.
      properties:
        reply:
          type: object
          properties:
            automatically_upload_defined_issue_data_files:
              type: boolean
              description: Indicates whether defined issue data files are currently uploaded automatically for analysis.
            automatically_apply_advanced_analysis_exceptions:
              type: boolean
              description: Indicates whether advanced analysis exceptions are currently applied automatically.
```

## The SetAdvancedAnalysisRequest object

```yaml
components:
  schemas:
    SetAdvancedAnalysisRequest:
      type: object
      description: Request payload for updating advanced analysis configuration.
      properties:
        request_data:
          type: object
          required:
          - automatically_upload_defined_issue_data_files
          - automatically_apply_advanced_analysis_exceptions
          properties:
            automatically_upload_defined_issue_data_files:
              type: boolean
              description: Set to `true` to automatically upload defined issue data files for analysis.
            automatically_apply_advanced_analysis_exceptions:
              type: boolean
              description: Set to `true` to automatically apply advanced analysis exceptions.
          additionalProperties: false
```

## The EndpointAdministrationCleanupResponse object

```yaml
components:
  schemas:
    EndpointAdministrationCleanupResponse:
      type: object
      description: Current endpoint administration cleanup configuration.
      properties:
        reply:
          type: object
          properties:
            periodic_duplicate_cleanup:
              type: boolean
              description: Indicates whether periodic cleanup of duplicate endpoints is currently enabled.
            host_name:
              type: boolean
              nullable: true
              description: Indicates whether hostname is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            ip:
              type: boolean
              nullable: true
              description: Indicates whether IP address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            mac:
              type: boolean
              nullable: true
              description: Indicates whether MAC address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            time_interval_hours:
              type: integer
              enum:
              - 6
              - 12
              - 24
              - 168
              nullable: true
              description: |
                The current time interval in hours between cleanup runs. Null if cleanup has never been configured.
                Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
```

## The SetEndpointAdministrationCleanupRequest object

```yaml
components:
  schemas:
    SetEndpointAdministrationCleanupRequest:
      type: object
      description: Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
      properties:
        request_data:
          type: object
          required:
          - periodic_duplicate_cleanup
          properties:
            periodic_duplicate_cleanup:
              type: boolean
              description: Set to `true` to enable periodic cleanup of duplicate endpoints.
            host_name:
              type: boolean
              nullable: true
              description: Set to `true` to use hostname as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            ip:
              type: boolean
              nullable: true
              description: Set to `true` to use IP address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            mac:
              type: boolean
              nullable: true
              description: Set to `true` to use MAC address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            time_interval_hours:
              type: integer
              enum:
              - 6
              - 12
              - 24
              - 168
              nullable: true
              description: |
                Specify the time interval in hours between cleanup runs. Required when `periodic_duplicate_cleanup` is `true`.
                Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
          additionalProperties: false
```
