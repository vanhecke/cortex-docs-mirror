# Data Sources

Path: Cortex XDR 6.x APIs > ASPM, CICD and Application Security > Data Sources
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/aspm-cicd-and-application-security/data-sources
Part: 3 of 5
## Create AppSec Data Sources

> Create a new data source instance to connect an external system to your Cortex environment.\
> \
> > **Required license:** \
> >\
> > Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/data_source_instances":
    post:
      operationId: CreateDataSourceInstance
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Integration"
        '422':
          description: Validation error.
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code identifying the type of validation failure.
                  message:
                    type: string
                    description: Human-readable message describing the validation error.
                  details:
                    type: object
                    description: Detailed validation error information, keyed by field path.
                    additionalProperties:
                      type: object
                      properties:
                        message:
                          type: string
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
              "$ref": "#/components/schemas/CreateIntegrationBody"
      summary: Create AppSec Data Sources
      tags:
      - Data Sources
      description: "Create a new data source instance to connect an external system to your Cortex environment.\n\n> **Required license:** \n>\n> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on."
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
```

## Get an AppSec Data Source

> Retrieve the details of a specific data source instance identified by its ID.\
> \
> > **Required license:** \
> >\
> > Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/data_source_instances/{id}":
    get:
      tags:
      - Data Sources
      summary: Get an AppSec Data Source
      description: "Retrieve the details of a specific data source instance identified by its ID.\n\n> **Required license:** \n>\n> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on."
      operationId: GetDataSourceInstance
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
      - name: id
        in: path
        description: Unique ID of the data source instance to retrieve. You can retrieve this value from the `id` field in the response of [Get all Data Sources](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/data-sources#get-public_api-appsec-v1-data_source_instances) or [Create Appsec Data Sources](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/data-sources#post-public_api-appsec-v1-data_source_instances) endpoint.
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Integration"
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code identifying the type of error.
                  message:
                    type: string
                    description: Human-readable message describing the error.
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

