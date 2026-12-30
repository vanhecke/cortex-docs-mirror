# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 23 of 31
## The UpdateScanConfigurationPublicInput object

```yaml
components:
  schemas:
    UpdateScanConfigurationPublicInput:
      type: object
      additionalProperties: false
      properties:
        excludedPaths:
          type: array
          items:
            type: string
        prScanning:
          "$ref": "#/components/schemas/PRScanning"
        taggingBot:
          "$ref": "#/components/schemas/TaggingBot"
        scanners:
          type: object
          properties:
            SECRETS:
              type: object
              properties:
                isEnabled:
                  type: boolean
                scanOptions:
                  "$ref": "#/components/schemas/Partial_any_"
            SCA:
              "$ref": "#/components/schemas/Omit_ScannerConfig.scanOptions_"
            IAC:
              "$ref": "#/components/schemas/Omit_ScannerConfig.scanOptions_"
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
    Partial_any_:
      type: object
      description: Make all properties in T optional
      properties:
        gitHistory:
          type: boolean
        secretValidation:
          type: boolean
    Omit_ScannerConfig.scanOptions_:
      "$ref": "#/components/schemas/Pick_ScannerConfig.Exclude_keyofScannerConfig.scanOptions__"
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

## The Omit_ScannerConfig.scanOptions_ object

```yaml
components:
  schemas:
    Omit_ScannerConfig.scanOptions_:
      "$ref": "#/components/schemas/Pick_ScannerConfig.Exclude_keyofScannerConfig.scanOptions__"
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

