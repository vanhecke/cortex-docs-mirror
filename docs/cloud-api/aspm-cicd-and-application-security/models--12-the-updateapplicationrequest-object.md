# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 12 of 31
## The UpdateApplicationRequest object

```yaml
components:
  schemas:
    UpdateApplicationRequest:
      type: object
      additionalProperties: false
      description: Body for updating an existing application. Every field is optional, only the fields present are modified (partial update); omitted fields are left unchanged.
      properties:
        businessCriticality:
          "$ref": "#/components/schemas/BusinessCriticality"
        businessUnit:
          type: string
          description: Business unit responsible for the asset.
        description:
          type: string
          description: Description providing additional details about the asset.
        compliance:
          type: array
          items:
            "$ref": "#/components/schemas/Compliance"
        businessOwner:
          type: array
          description: Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
          items:
            type: string
        status:
          "$ref": "#/components/schemas/ApplicationStatus"
        type:
          type: array
          items:
            "$ref": "#/components/schemas/ApplicationType"
        deploymentType:
          type: array
          items:
            "$ref": "#/components/schemas/DeploymentType"
        dataClassification:
          "$ref": "#/components/schemas/DataClassification"
        applicationExposure:
          "$ref": "#/components/schemas/ApplicationExposure"
        vpEngOwners:
          type: array
          description: Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        securityChampionOwners:
          type: array
          description: Security champion(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        devopsItOwners:
          type: array
          description: DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        notificationLink:
          type: string
          description: External link to the application's notification channel, such as a Slack or Microsoft Teams channel.
        ticketingLink:
          type: string
          description: External ticketing or project management link for the application, such as a Jira project.
        tags:
          description: Free-form key/value labels. Max 7 tags. Replaces the tag set when provided.
          type: object
        observationTime:
          type: number
          format: double
          description: Ignored during updates. Accepted for backward compatibility and type validation, but not persisted.
        creationType:
          allOf:
          - "$ref": "#/components/schemas/CreationType"
          description: Ignored during updates. Accepted for backward compatibility, but not persisted. This field is immutable after creation.
        assetSelectionValues:
          allOf:
          - "$ref": "#/components/schemas/AssetSelectionValues"
          description: Resolved asset-selection values. Updating this field re-resolves the selection criteria and re-triggers the application workflow.
    BusinessCriticality:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
      description: The operational importance of the asset.
    Compliance:
      enum:
      - PCI-DSS
      - ISO 27001
      - SOX
      - NIST
      - GDPR
      - CCPA
      - HIPAA
      - FedRAMP
      type: string
      description: The compliance status or requirement category for an asset.
    ApplicationStatus:
      enum:
      - SUNSET
      - ACTIVE
      - DEMO
      - DORMANT
      - IN_DEVELOPMENT
      type: string
      description: "Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. \n\n- `ACTIVE` is the default. \n- `SUNSET` indicates the application is being phased out (issues are more tolerated).\n- `DEMO` indicates a non-production demo instance. \n- `DORMANT` indicates the application is temporarily down. \n- `IN_DEVELOPMENT` indicates the application is not yet in production."
    ApplicationType:
      enum:
      - SAAS
      - MOBILE
      - AI
      - DESKTOP
      - OTHER
      type: string
      description: Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
    DeploymentType:
      enum:
      - IAAS
      - K8S
      - PAAS
      - HYBRID
      - ON_PREMISES
      - N/A
      type: string
      description: Specifies how the application is deployed. An application can have multiple deployment types.
      title: Deployment Type
    DataClassification:
      enum:
      - CONFIDENTIAL
      - PUBLIC
      - HIGHLY_SENSITIVE
      - UNKNOWN
      type: string
      description: Specifies the application’s data classification.
      title: Data Classification
    ApplicationExposure:
      enum:
      - EXTERNAL
      - INTERNAL
      - UNKNOWN
      type: string
      description: |-
        Specifies whether the application can be accessed from the public internet or is restricted to internal environments:

        - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic.
        - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet.
        - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
    CreationType:
      enum:
      - Auto
      - Manual
      - Import
      type: string
      description: "Defines how the application asset is created.\n* `Auto` — created automatically by a system-defined criteria.\n* `Manual` — created explicitly by a user or via the public API. \n* `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update."
    AssetSelectionValues:
      anyOf:
      - items:
          type: string
        type: array
        description: Used for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER filter types. Each string is a URL or identifier value.
      - items:
          properties:
            value:
              type: string
            key:
              type: string
          required:
          - value
          - key
          type: object
        type: array
        description: Used for RESOURCE_TAG filter type. Each object is a `{key, value}` tag pair.
      - items:
          properties:
            namespace:
              type: string
            clusterId:
              type: string
          required:
          - namespace
          - clusterId
          type: object
        type: array
        description: Used for K8S_NAMESPACE filter type. Each object identifies a specific namespace within a cluster.
      description: 'The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.'
```

## The CIScansResponse object

```yaml
components:
  schemas:
    CIScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        repositoryId:
          type: string
          description: ID of the scanned repository
        integrationId:
          type: string
        scanId:
          type: string
        provider:
          type: string
        blockingPolicyName:
          type: string
        blockingPolicyId:
          type: string
        ciStatus:
          "$ref": "#/components/schemas/ScanStatus"
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: The timestamp of the last scan execution
        branchName:
          type: string
          description: The name of the branch analyzed during the scan
        organizationName:
          type: string
          description: Name of the organization owning the repository
        repoName:
          type: string
          description: Name of the scanned repository
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanStatus:
      enum:
      - ERROR
      - FAILED
      - IN_PROGRESS
      - PASSED
      - PASSED_WITH_ISSUES
      type: string
      description: |-
        Status of the PR scan. Valid values include:
        - `PASSED`
        - `PASSED_WITH_ISSUES`
        - `BLOCKED`
        - `IN_PROGRESS`
        - `ERROR`
        - `FAILED`
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
```

