# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 24 of 31
## The Pick_ScannerConfig.Exclude_keyofScannerConfig.scanOptions__ object

```yaml
components:
  schemas:
    Pick_ScannerConfig.Exclude_keyofScannerConfig.scanOptions__:
      type: object
      description: From T, pick a set of properties whose keys are in the union K
      properties:
        name:
          type: string
        description:
          type: string
        status:
          "$ref": "#/components/schemas/RepositoryStatus"
        creationDate:
          type: string
        defaultBranch:
          type: string
        diskSize:
          type: number
          format: double
        externalId:
          type: string
        id:
          type: string
        integrationId:
          type: string
        isArchived:
          type: boolean
        isBillable:
          type: boolean
        isForked:
          type: boolean
        isPublic:
          type: boolean
        isSelected:
          type: boolean
        lastScanDate:
          type: string
        observationTime:
          type: number
          format: double
        organizationId:
          type: string
        owner:
          type: string
        projectId:
          type: string
        scanConfiguration:
          "$ref": "#/components/schemas/ScanConfiguration"
        scannedBranch:
          type: string
        scannedBranches:
          type: array
          items:
            "$ref": "#/components/schemas/Branch"
        source:
          "$ref": "#/components/schemas/IntegrationType"
        url:
          type: string
      required:
      - name
      - description
      - status
      - creationDate
      - defaultBranch
      - externalId
      - id
      - integrationId
      - isArchived
      - isBillable
      - isForked
      - isPublic
      - isSelected
      - organizationId
      - owner
      - scannedBranch
      - source
      - url
    RepositoryStatus:
      type: object
      additionalProperties:
        "$ref": "#/components/schemas/RepositoryStatusDetails"
      properties:
        apiRead:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        apiWrite:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        clone:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        connection:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        webhookSubscription:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        token:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
      required:
      - apiRead
      - apiWrite
      - clone
      - connection
      - webhookSubscription
      - token
    RepositoryStatusDetails:
      type: object
      additionalProperties: false
      properties:
        reason:
          type: string
        status:
          "$ref": "#/components/schemas/StatusValue"
      required:
      - status
    StatusValue:
      type: string
      enum:
      - INVALID
      - VALID
    ScanConfiguration:
      type: object
      title: ScanConfiguration
      description: The configuration of an Application Security code scanner
      additionalProperties: false
      properties:
        excludedPaths:
          type: array
          items:
            type: string
        prScanning:
          "$ref": "#/components/schemas/PRScanning"
        scanners:
          "$ref": "#/components/schemas/ScannerTypes"
        taggingBot:
          "$ref": "#/components/schemas/TaggingBot"
    PRScanning:
      type: object
      description: Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
      additionalProperties: false
      properties:
        blockOnError:
          type: boolean
        isEnabled:
          type: boolean
          description: Indicates whether the PR scan is enabled
      required:
      - blockOnError
      - isEnabled
    ScannerTypes:
      type: object
      title: ScannerTypes
      description: 'Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans'
      additionalProperties: false
      properties:
        GIT_HISTORY:
          "$ref": "#/components/schemas/ScannerConfig"
        IAC:
          "$ref": "#/components/schemas/ScannerConfig"
        SCA:
          "$ref": "#/components/schemas/ScannerConfig"
        SECRETS:
          "$ref": "#/components/schemas/ScannerConfig"
      required:
      - GIT_HISTORY
      - IAC
      - SCA
      - SECRETS
    ScannerConfig:
      type: object
      title: ScannerConfig
      description: Scanner configuration
      additionalProperties: false
      properties:
        isEnabled:
          type: boolean
          description: Indicates whether this scanner is enabled
        scanOptions:
          type: object
          additionalProperties:
            type: boolean
      required:
      - isEnabled
    TaggingBot:
      type: object
      additionalProperties: false
      properties:
        tagModuleBlocks:
          type: boolean
        tagResourceBlocks:
          type: boolean
      required:
      - tagModuleBlocks
      - tagResourceBlocks
    Branch:
      type: object
      additionalProperties: false
      properties:
        diskSize:
          type: number
          format: double
        firstScanDate:
          type: string
          description: Timestamp of the first scan performed
        id:
          type: string
          description: Branch ID
        isPrimary:
          type: boolean
          description: Indicates whether or not the branch is the primary branch
        lastApiCallDate:
          type: string
        lastCloneDate:
          type: string
        lastCloneSha:
          type: string
        lastScanDate:
          type: string
          description: Timestamp of the last scan execution
        name:
          type: string
          description: Branch name
        repositoryId:
          type: string
          description: Repository ID
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
```

## The Partial_any_ object

```yaml
components:
  schemas:
    Partial_any_:
      type: object
      description: Make all properties in T optional
      properties:
        gitHistory:
          type: boolean
        secretValidation:
          type: boolean
```

## The UrlIntegrationType object

```yaml
components:
  schemas:
    UrlIntegrationType:
      enum:
      - github
      - github-enterprise
      - gitlab
      - gitlab-self-managed
      - azure-repos
      - cortex-cli
      - bitbucket
      - bitbucket-datacenter
      - aws-code-commit
      - hcp-tfc-run-tasks
      - hcp-tfe-run-tasks
      - sonar-qube
      - veracode
      - semgrep
      - circle-ci-cd
      - jenkins-server
      - aws-code-build
      - circle-ci
      - github-actions
      - jenkins
      - collector
      - snyk
      - jfrog
      type: string
```

## The UrlIntegrationTypeCategory object

```yaml
components:
  schemas:
    UrlIntegrationTypeCategory:
      type: string
      enum:
      - external-vendor-integrations
      - vcs-integrations
      - ci-cd-scanning-integrations
      - cli-integrations
```

## The Integration object

```yaml
components:
  schemas:
    Integration:
      type: object
      title: Integration
      description: Integration details
      additionalProperties: false
      required:
      - creationDate
      - id
      - lastUpdateDate
      - type
      properties:
        creationDate:
          type: string
          description: Date and time when the data source instance was created.
        domain:
          "$ref": "#/components/schemas/IntegrationDomain"
        id:
          type: string
          description: Unique identifier (ID) of the data source instance.
        instanceVersion:
          type: string
          description: Version of the data source instance configuration.
        lastUpdateDate:
          type: string
          description: Date and time when the data source instance was last updated.
        scanTypes:
          type: object
          additionalProperties:
            "$ref": "#/components/schemas/scanType"
        selectionType:
          "$ref": "#/components/schemas/SelectionType"
        selfSignedCertificate:
          type: string
          description: PEM-encoded self-signed certificate used for secure communication with the data source.
        state:
          type: array
          description: Integration state
          items:
            type: string
        status:
          "$ref": "#/components/schemas/IntegrationStatus"
        statusDetails:
          type: object
          additionalProperties:
            "$ref": "#/components/schemas/IntegrationStatusDetails"
        tenantId:
          type: string
          description: Tenant ID that owns this data source instance.
        transporter:
          "$ref": "#/components/schemas/Transporter"
        type:
          "$ref": "#/components/schemas/IntegrationType"
        typeCategory:
          "$ref": "#/components/schemas/TypeCategory"
        uniqueIdentifier:
          type: string
          description: Unique identifier of the integration
    IntegrationDomain:
      type: object
      title: IntegrationDomain
      description: Domain configuration specifying the hostname and protocol for the data source instance
      additionalProperties: false
      required:
      - hostname
      - protocol
      properties:
        hostname:
          type: string
          description: Hostname or domain name of the external data source.
        protocol:
          "$ref": "#/components/schemas/IntegrationProtocol"
    IntegrationProtocol:
      type: string
      enum:
      - http
      - https
      title: IntegrationProtocol
      description: Communication protocol used to connect to the data source.
    scanType:
      type: object
      additionalProperties: false
      description: Configuration for a specific scan type within a data source instance.
      required:
      - isEnabled
      properties:
        isEnabled:
          type: boolean
          description: Indicates whether this scan type is enabled for the data source instance.
    SelectionType:
      type: string
      enum:
      - CURRENT_STATE
      - CURRENT_STATE_AND_FUTURE
      - CURRENT_STATE_PENDING
      - MANUAL_SELECTION
      description: Defines how repositories are selected for scanning within a data source instance.
    IntegrationStatus:
      type: string
      enum:
      - COMPLETED
      - CONNECTED
      - DESTROYING
      - DISABLED
      - ERROR
      - PENDING
      - TEMPORARY
      - TRANSPORTER_CONNECTION_DISABLED
      - WARNING
      title: IntegrationStatus
      description: |-
        Current connection status of the data source instance.
        - `COMPLETED` — The data source instance setup is complete and operational.
        - `CONNECTED` — The data source instance is actively connected.
        - `DESTROYING` — The data source instance is being removed.
        - `DISABLED` — The data source instance is disabled and not actively scanning.
        - `ERROR` — The data source instance encountered an error and requires attention.
        - `PENDING` — The data source instance is being set up and is not yet active.
        - `TEMPORARY` — The data source instance is in a temporary state during configuration.
        - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled.
        - `WARNING` — The data source instance is operational but has warnings that may require attention.
    IntegrationStatusDetails:
      description: Detailed status information for a specific component of the data source instance.
      properties:
        error:
          type: string
          description: Error code or identifier if the component is in an error state.
        message:
          type: string
          description: Human-readable message providing additional context about the status.
        status:
          "$ref": "#/components/schemas/StatusValue"
        timestamp:
          type: string
          description: ISO 8601 timestamp indicating when the status was last evaluated.
      required:
      - status
      type: object
      additionalProperties: false
    StatusValue:
      type: string
      enum:
      - INVALID
      - VALID
    Transporter:
      description: Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
      properties:
        brokerDeviceId:
          type: string
          description: Unique identifier of the broker device used for the transporter connection.
        connectionName:
          type: string
          description: Name of the transporter connection.
      required:
      - brokerDeviceId
      - connectionName
      type: object
      additionalProperties: false
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
    TypeCategory:
      type: string
      description: |-
        Category classification of the data source instance type.
        - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations.
        - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
      enum:
      - DEFAULT
      - EXTERNAL_VENDOR_INTEGRATIONS
```

## The IntegrationDomain object

```yaml
components:
  schemas:
    IntegrationDomain:
      type: object
      title: IntegrationDomain
      description: Domain configuration specifying the hostname and protocol for the data source instance
      additionalProperties: false
      required:
      - hostname
      - protocol
      properties:
        hostname:
          type: string
          description: Hostname or domain name of the external data source.
        protocol:
          "$ref": "#/components/schemas/IntegrationProtocol"
    IntegrationProtocol:
      type: string
      enum:
      - http
      - https
      title: IntegrationProtocol
      description: Communication protocol used to connect to the data source.
```

## The IntegrationProtocol object

```yaml
components:
  schemas:
    IntegrationProtocol:
      type: string
      enum:
      - http
      - https
      title: IntegrationProtocol
      description: Communication protocol used to connect to the data source.
```

## The scanType object

```yaml
components:
  schemas:
    scanType:
      type: object
      additionalProperties: false
      description: Configuration for a specific scan type within a data source instance.
      required:
      - isEnabled
      properties:
        isEnabled:
          type: boolean
          description: Indicates whether this scan type is enabled for the data source instance.
```

## The SelectionType object

```yaml
components:
  schemas:
    SelectionType:
      type: string
      enum:
      - CURRENT_STATE
      - CURRENT_STATE_AND_FUTURE
      - CURRENT_STATE_PENDING
      - MANUAL_SELECTION
      description: Defines how repositories are selected for scanning within a data source instance.
```

## The IntegrationStatus object

```yaml
components:
  schemas:
    IntegrationStatus:
      type: string
      enum:
      - COMPLETED
      - CONNECTED
      - DESTROYING
      - DISABLED
      - ERROR
      - PENDING
      - TEMPORARY
      - TRANSPORTER_CONNECTION_DISABLED
      - WARNING
      title: IntegrationStatus
      description: |-
        Current connection status of the data source instance.
        - `COMPLETED` — The data source instance setup is complete and operational.
        - `CONNECTED` — The data source instance is actively connected.
        - `DESTROYING` — The data source instance is being removed.
        - `DISABLED` — The data source instance is disabled and not actively scanning.
        - `ERROR` — The data source instance encountered an error and requires attention.
        - `PENDING` — The data source instance is being set up and is not yet active.
        - `TEMPORARY` — The data source instance is in a temporary state during configuration.
        - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled.
        - `WARNING` — The data source instance is operational but has warnings that may require attention.
```

## The IntegrationStatusDetails object

```yaml
components:
  schemas:
    IntegrationStatusDetails:
      description: Detailed status information for a specific component of the data source instance.
      properties:
        error:
          type: string
          description: Error code or identifier if the component is in an error state.
        message:
          type: string
          description: Human-readable message providing additional context about the status.
        status:
          "$ref": "#/components/schemas/StatusValue"
        timestamp:
          type: string
          description: ISO 8601 timestamp indicating when the status was last evaluated.
      required:
      - status
      type: object
      additionalProperties: false
    StatusValue:
      type: string
      enum:
      - INVALID
      - VALID
```

## The Transporter object

```yaml
components:
  schemas:
    Transporter:
      description: Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
      properties:
        brokerDeviceId:
          type: string
          description: Unique identifier of the broker device used for the transporter connection.
        connectionName:
          type: string
          description: Name of the transporter connection.
      required:
      - brokerDeviceId
      - connectionName
      type: object
      additionalProperties: false
```

## The TypeCategory object

```yaml
components:
  schemas:
    TypeCategory:
      type: string
      description: |-
        Category classification of the data source instance type.
        - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations.
        - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
      enum:
      - DEFAULT
      - EXTERNAL_VENDOR_INTEGRATIONS
```

