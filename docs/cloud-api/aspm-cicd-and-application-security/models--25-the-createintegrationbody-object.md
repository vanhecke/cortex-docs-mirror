# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 25 of 31
## The CreateIntegrationBody object

```yaml
components:
  schemas:
    CreateIntegrationBody:
      type: object
      description: Define the integration configuration
      additionalProperties: false
      required:
      - type
      properties:
        type:
          "$ref": "#/components/schemas/IntegrationType"
        domain:
          "$ref": "#/components/schemas/IntegrationDomain"
        credentials:
          "$ref": "#/components/schemas/Partial_IntegrationCredentials_"
        uniqueProperties:
          "$ref": "#/components/schemas/Record_string.unknown_"
        transporter:
          "$ref": "#/components/schemas/Transporter"
        selfSignedCertificate:
          type: string
          description: PEM-encoded self-signed certificate for secure communication.
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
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
    Partial_IntegrationCredentials_:
      type: object
      description: Authentication credentials required to connect to the external data source. All properties are optional to support different authentication methods.
      properties:
        type:
          "$ref": "#/components/schemas/IntegrationCredentialsType"
        token:
          type: string
          description: Authentication token, such as a personal access token (PAT), used to authenticate with the data source.
        refreshToken:
          type: string
          description: Refresh token used to obtain a new authentication token when the current one expires.
        clientId:
          type: string
          description: Client ID for OAuth-based authentication with the data source.
        clientSecret:
          type: string
          description: Client secret for OAuth-based authentication with the data source.
        username:
          type: string
          description: Username for basic authentication with the data source.
        password:
          type: string
          description: Password for basic authentication with the data source.
        webhookAuthKeyId:
          type: string
          description: Webhook authentication key ID used for webhook-based integrations.
        webhookAuthKey:
          type: string
          description: Authentication key used to validate incoming webhook requests from the data source.
    IntegrationCredentialsType:
      type: string
      enum:
      - OAUTH
      - PAT
      description: Type of authentication method used for the data source connection.
    Record_string.unknown_:
      type: object
      description: A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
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

## The Partial_IntegrationCredentials_ object

```yaml
components:
  schemas:
    Partial_IntegrationCredentials_:
      type: object
      description: Authentication credentials required to connect to the external data source. All properties are optional to support different authentication methods.
      properties:
        type:
          "$ref": "#/components/schemas/IntegrationCredentialsType"
        token:
          type: string
          description: Authentication token, such as a personal access token (PAT), used to authenticate with the data source.
        refreshToken:
          type: string
          description: Refresh token used to obtain a new authentication token when the current one expires.
        clientId:
          type: string
          description: Client ID for OAuth-based authentication with the data source.
        clientSecret:
          type: string
          description: Client secret for OAuth-based authentication with the data source.
        username:
          type: string
          description: Username for basic authentication with the data source.
        password:
          type: string
          description: Password for basic authentication with the data source.
        webhookAuthKeyId:
          type: string
          description: Webhook authentication key ID used for webhook-based integrations.
        webhookAuthKey:
          type: string
          description: Authentication key used to validate incoming webhook requests from the data source.
    IntegrationCredentialsType:
      type: string
      enum:
      - OAUTH
      - PAT
      description: Type of authentication method used for the data source connection.
```

## The IntegrationCredentialsType object

```yaml
components:
  schemas:
    IntegrationCredentialsType:
      type: string
      enum:
      - OAUTH
      - PAT
      description: Type of authentication method used for the data source connection.
```

## The Record_string.unknown_ object

```yaml
components:
  schemas:
    Record_string.unknown_:
      type: object
      description: A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
```

## The UpdateIntegrationPublicBody object

```yaml
components:
  schemas:
    UpdateIntegrationPublicBody:
      type: object
      title: UpdateIntegrationPublicBody
      description: Define the integration details
      additionalProperties: false
      properties:
        selectionType:
          "$ref": "#/components/schemas/SelectionType"
        state:
          type: array
          description: |-
            To update the integration for specific repositories, specify them here in the following format:

            `"state":"["org1"/"repo_name1", "org2"/"repo_name2"]`
          items:
            type: string
        externalProjects:
          type: array
          items:
            "$ref": "#/components/schemas/ExternalProjectInput"
        uniqueProperties:
          "$ref": "#/components/schemas/Record_string.unknown_"
    SelectionType:
      type: string
      enum:
      - CURRENT_STATE
      - CURRENT_STATE_AND_FUTURE
      - CURRENT_STATE_PENDING
      - MANUAL_SELECTION
      description: Defines how repositories are selected for scanning within a data source instance.
    ExternalProjectInput:
      type: object
      additionalProperties: false
      properties:
        branchName:
          type: string
          nullable: true
          description: Name of the branch
        externalBranchName:
          type: string
          nullable: true
          description: Name of the external branch
        externalId:
          type: string
          description: External ID
        externalProjectId:
          type: string
          nullable: true
          description: External project ID
        repoId:
          type: string
          nullable: true
          description: Repository ID
      required:
      - branchName
      - externalBranchName
      - externalId
      - externalProjectId
      - repoId
    Record_string.unknown_:
      type: object
      description: A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
```

## The ExternalProjectInput object

```yaml
components:
  schemas:
    ExternalProjectInput:
      type: object
      additionalProperties: false
      properties:
        branchName:
          type: string
          nullable: true
          description: Name of the branch
        externalBranchName:
          type: string
          nullable: true
          description: Name of the external branch
        externalId:
          type: string
          description: External ID
        externalProjectId:
          type: string
          nullable: true
          description: External project ID
        repoId:
          type: string
          nullable: true
          description: Repository ID
      required:
      - branchName
      - externalBranchName
      - externalId
      - externalProjectId
      - repoId
```

## The SetPersistBranchesApi object

```yaml
components:
  schemas:
    SetPersistBranchesApi:
      type: object
      additionalProperties: false
      properties:
        selectedBranches:
          type: array
          items:
            type: string
        primaryBranch:
          type: string
      required:
      - selectedBranches
      - primaryBranch
```

