# Data Sources

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Data Sources
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/data-sources
Part: 2 of 5
## Get all Data Sources

> Retrieve a list of all data source instances configured in your Cortex environment. You can filter the results by data source type and category.\
> \
> > **Required license:** \
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/data_source_instances":
    get:
      tags:
      - Data Sources
      summary: Get all Data Sources
      description: "Retrieve a list of all data source instances configured in your Cortex environment. You can filter the results by data source type and category.\n\n> **Required license:** \n>\n> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus."
      operationId: GetDataSourceInstances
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
      - name: type
        in: query
        description: Type of data source instance to retrieve.
        required: false
        schema:
          "$ref": "#/components/schemas/UrlIntegrationType"
      - name: type_category
        in: query
        description: Category of data source instances to retrieve.
        required: false
        schema:
          "$ref": "#/components/schemas/UrlIntegrationTypeCategory"
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: array
                items:
                  allOf:
                  - "$ref": "#/components/schemas/Integration"
                  - type: object
                    required:
                    - repositoriesCount
                    properties:
                      repositoriesCount:
                        type: number
                        format: double
                        description: Total number of repositories associated with this data source instance.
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
    UrlIntegrationTypeCategory:
      type: string
      enum:
      - external-vendor-integrations
      - vcs-integrations
      - ci-cd-scanning-integrations
      - cli-integrations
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

