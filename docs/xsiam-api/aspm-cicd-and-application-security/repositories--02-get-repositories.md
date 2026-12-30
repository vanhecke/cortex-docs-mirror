# Repositories

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Repositories
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/repositories
Part: 2 of 3
## Get repositories

> Get details on all repositories integrated with Cortex Cloud Application Security, providing detailed information and insights into repository artifacts, configurations, and dependencies.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/repositories":
    get:
      tags:
      - Repositories
      summary: Get repositories
      description: |-
        Get details on all repositories integrated with Cortex Cloud Application Security, providing detailed information and insights into repository artifacts, configurations, and dependencies.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      operationId: GetRepositoryAssets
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
      - name: source
        in: query
        required: false
        schema:
          type: array
          items:
            "$ref": "#/components/schemas/IntegrationType"
      - name: search
        in: query
        required: false
        schema:
          type: string
      - name: offset
        in: query
        required: false
        schema:
          type: number
      - name: limit
        in: query
        required: false
        schema:
          type: number
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: array
                items:
                  "$ref": "#/components/schemas/Omit_Repository.assetId_"
components:
  schemas:
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
    Omit_Repository.assetId_:
      "$ref": "#/components/schemas/Pick_Repository.Exclude_keyofRepository.assetId__"
    Pick_Repository.Exclude_keyofRepository.assetId__:
      type: object
      title: RepositoryResponse
      properties:
        name:
          type: string
          description: The name of the repository in the version control system (VCS)
        description:
          type: string
          description: Description describing the repository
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
          description: Repository ID
        integrationId:
          type: string
        isArchived:
          type: boolean
          description: Whether the repository is archived
        isBillable:
          type: boolean
          description: Whether the repository is billable
        isForked:
          type: boolean
          description: Whether the repository is forked
        isPublic:
          type: boolean
          description: Whether the repository is public
        isSelected:
          type: boolean
          description: Whether the repository is selected
        lastScanDate:
          type: string
        observationTime:
          type: number
          format: double
          description: The date the repository was last updated
        organizationId:
          type: string
        owner:
          type: string
          description: Repository owner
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
        status:
          "$ref": "#/components/schemas/RepositoryStatus"
        url:
          type: string
          description: URL of the repository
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
```

## Get a repository

> Get details on the Application Security repository specified by its asset ID.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/repositories/{assetId}":
    get:
      tags:
      - Repositories
      summary: Get a repository
      description: |-
        Get details on the Application Security repository specified by its asset ID.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      operationId: GetRepositoryAssetByAssetId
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
      - name: assetId
        in: path
        description: Asset ID
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Omit_Repository.assetId_"
components:
  schemas:
    Omit_Repository.assetId_:
      "$ref": "#/components/schemas/Pick_Repository.Exclude_keyofRepository.assetId__"
    Pick_Repository.Exclude_keyofRepository.assetId__:
      type: object
      title: RepositoryResponse
      properties:
        name:
          type: string
          description: The name of the repository in the version control system (VCS)
        description:
          type: string
          description: Description describing the repository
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
          description: Repository ID
        integrationId:
          type: string
        isArchived:
          type: boolean
          description: Whether the repository is archived
        isBillable:
          type: boolean
          description: Whether the repository is billable
        isForked:
          type: boolean
          description: Whether the repository is forked
        isPublic:
          type: boolean
          description: Whether the repository is public
        isSelected:
          type: boolean
          description: Whether the repository is selected
        lastScanDate:
          type: string
        observationTime:
          type: number
          format: double
          description: The date the repository was last updated
        organizationId:
          type: string
        owner:
          type: string
          description: Repository owner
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
        status:
          "$ref": "#/components/schemas/RepositoryStatus"
        url:
          type: string
          description: URL of the repository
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
```

