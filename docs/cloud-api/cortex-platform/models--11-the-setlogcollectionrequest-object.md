# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 11 of 11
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
