# Applications

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications
Part: 5 of 9
```yaml
security: []
paths:
  "/public_api/appsec/v1/application/{applicationId}":
    get:
      operationId: GetApplication
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetApplicationResponse"
      parameters:
      - in: path
        name: applicationId
        description: Unique ID of the Application
        required: true
        schema:
          type: string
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
      summary: Get an application
      tags:
      - Applications
      description: |
        Retrieves the metadata for a specific Business Application asset using its unique ID.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    GetApplicationResponse:
      allOf:
      - "$ref": "#/components/schemas/ExtendedFields"
      - properties:
          assetSelectionValues:
            "$ref": "#/components/schemas/AssetSelectionValues"
        type: object
      description: Full application metadata (ExtendedFields) plus the resolved assetSelectionValues.
    ExtendedFields:
      type: object
      additionalProperties: false
      description: Exposure attributes associated with the asset.
      properties:
        criteria:
          type: array
          description: Identifiers of the criteria that associate assets with the application.
          items:
            type: string
        criteriaId:
          type: string
          description: A unique identifier of the criteria.
        criteriaName:
          type: string
          description: Name of the criteria.
        risk:
          type: number
          format: double
          description: Calculated risk score associated with the criteria or asset.
        id:
          type: string
          description: Unique identifier of the resource.
        strongId:
          type: string
          description: Globally unique, immutable identifier for the resource.
        name:
          type: string
          description: Name of the application asset.
        description:
          type: string
          description: Description providing additional details about the asset.
        category:
          description: The category of the asset.
          type: string
          enum:
          - Business Application
        exposures:
          type: array
          items:
            "$ref": "#/components/schemas/Exposures"
        coverage:
          type: number
          format: double
          description: Security coverage percentage across the application assets.
        businessCriticality:
          "$ref": "#/components/schemas/BusinessCriticality"
        businessUnit:
          type: string
          description: Business unit responsible for the asset.
        creationType:
          "$ref": "#/components/schemas/CreationType"
        businessOwner:
          type: array
          description: Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
          items:
            type: string
        dataGovernance:
          "$ref": "#/components/schemas/DataGovernance"
        compliance:
          "$ref": "#/components/schemas/Compliance"
        assetsCount:
          type: number
          format: double
          description: Total number of assets included in the response.
        config:
          type: object
          description: Configuration settings associated with the application.
          properties:
            unifyWithinProvider:
              type: boolean
              description: |-
                Controls whether matching applications are deduplicated and consolidated within the same provider.
                When `true`:

                **Code Criteria**: Repositories or projects within the same VCS provider (for example, within GitLab or within GitHub) that share identical names at the selected group-by level (such as repository, project/subgroup, or organization) are consolidated into a single Business Application rather than generating individual applications for each match.

                **Cloud Criteria**: Matching assets across multiple cloud accounts belonging to the same cloud provider (for example, across multiple AWS accounts within an organization) are unified into a single application instead of partitioning applications strictly by cloud account boundary.
            unifyAcrossProviders:
              type: boolean
              description: "Controls whether matching applications are deduplicated and consolidated across different providers. \n\n* When `true`, matching assets or projects originating from different providers (for example, matching repository or project names found in both GitHub and GitLab, or infrastructure resources across AWS and Azure) that share identical identifiers at the chosen grouping level are merged into a single multi-provider Business Application.\n* When `false`, separate Business Applications are created for each distinct provider even if they share the same project or repository name.\n\n**Note:** Enabling `unifyAcrossProviders` automatically enforces and locks `unifyWithinProvider` to `true`, as merging across providers requires unification within each individual provider first.\n\n"
            exposedToInternetOverride:
              type: boolean
              description: Allows to manually override the application's internet exposure status. When set to `true`, the Business Application is explicitly marked as external or internet-facing, overriding automated detection.
            lastRefreshDate:
              type: string
              format: date-time
              description: Date and time when the application data was last refreshed.
            assetSelection:
              "$ref": "#/components/schemas/ApplicationAssetSelection"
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
          description: Identifies the Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        securityChampionOwners:
          type: array
          description: Identifies the security champion(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        devopsItOwners:
          type: array
          description: Identifies the DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
          items:
            type: string
        notificationLink:
          type: string
          description: Specifies the external notification channel for the application, such as a Slack or Microsoft Teams channel.
        ticketingLink:
          type: string
          description: Specifies the external ticketing or project management link for the application, such as a Jira project.
        updatedAt:
          type: string
          format: date-time
          description: Date and time when the configuration was last updated.
        deletedAt:
          type: string
          format: date-time
          description: Date and time when the configuration was deleted.
        enrichStatus:
          "$ref": "#/components/schemas/ApplicationEnrichStatus"
        hasManualOverrides:
          type: boolean
          description: Indicates whether assets were manually added to or removed from the application.
    Exposures:
      enum:
      - DeployedToProduction
      - SensitiveData
      - ExternalAccessible
      type: string
      description: Represents the risks the system identifies on assets.
      title: Exposures
    BusinessCriticality:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
      description: The operational importance of the asset.
    CreationType:
      enum:
      - Auto
      - Manual
      - Import
      type: string
      description: "Defines how the application asset is created.\n* `Auto` — created automatically by a system-defined criteria.\n* `Manual` — created explicitly by a user or via the public API. \n* `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update."
    DataGovernance:
      enum:
      - PII
      - PCI
      - Financial
      - PHI
      - Sensitive
      type: string
      description: Type of data governance applied to the asset.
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
    ApplicationAssetSelection:
      type: object
      additionalProperties: false
      description: Define the logic for how specific technical assets must be linked to this application.
      title: Application Asset Selection
      required:
      - selectionType
      - section
      properties:
        selectionType:
          "$ref": "#/components/schemas/ApplicationAssetSelectionType"
        section:
          "$ref": "#/components/schemas/ApplicationBuilderStartSection"
        filter:
          "$ref": "#/components/schemas/ApplicationAssetSelectionFilter"
        assetIds:
          type: array
          description: A list of unique identifiers representing the assets to be included.
          items:
            type: string
    ApplicationAssetSelectionType:
      enum:
      - filter
      - assetIds
      type: string
      description: Method to select application assets.
    ApplicationBuilderStartSection:
      enum:
      - code
      - run
      type: string
      description: Identifies the functional section to which the asset selection applies.
    ApplicationAssetSelectionFilter:
      anyOf:
      - "$ref": "#/components/schemas/ManualAndRunCriteriaApplicationAssetSelectionFilter"
      - "$ref": "#/components/schemas/ApplicationAssetSelectionFilterValues"
      - type: string
      description: Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
      title: Application Asset Selection Filter
    ManualAndRunCriteriaApplicationAssetSelectionFilter:
      additionalProperties: false
      type: object
      title: Manual and Run Criteria Application Asset Selection Filter
      required:
      - values
      - filterType
      properties:
        values:
          type: array
          description: "If the filterType is `REPOSITORY`, enter the repository ID as the value. \nIf the filterType is `ORGANIZATION`, enter the organization URL of the provider."
          items:
            type: string
        provider:
          "$ref": "#/components/schemas/Provider"
        filterType:
          "$ref": "#/components/schemas/FilterType"
        accountId:
          type: string
    Provider:
      anyOf:
      - "$ref": "#/components/schemas/BuildProvider"
      - "$ref": "#/components/schemas/CodeProvider"
      - "$ref": "#/components/schemas/RunProvider"
      - "$ref": "#/components/schemas/DeployProvider"
    BuildProvider:
      enum:
      - CIRCLE_CI
      - JENKINS
      - GITLAB_CI
      - AZURE_PIPELINES
      - GITHUB_ACTIONS
      type: string
      description: Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
      title: Build Provider
    CodeProvider:
      enum:
      - GITLAB
      - GITHUB
      - BITBUCKET
      - AZURE_REPOS
      - AWS_CODE_COMMIT
      type: string
      description: |-
        Source code management (SCM) or code hosting provider.
        **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
      title: Code Provider
    RunProvider:
      enum:
      - GCP
      - AWS
      - AZURE
      type: string
      description: 'Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`'
      title: Run Provider
    DeployProvider:
      enum:
      - ACR
      - ECR
      - GAR
      - JFrog
      - Docker
      type: string
      description: Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
      title: Deploy Provider
    FilterType:
      anyOf:
      - "$ref": "#/components/schemas/CodeFilterType"
      - "$ref": "#/components/schemas/RunFilterType"
      description: The asset attribute used to filter assets from the selected provider.
    CodeFilterType:
      enum:
      - REPOSITORY
      - ORGANIZATION
      - CODE
      type: string
      title: Code Filter Type
      description: Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
    RunFilterType:
      enum:
      - K8S_NAMESPACE
      - K8S_CLUSTER
      - ORGANIZATION
      - RESOURCE_TAG
      - VPC
      - ACCOUNT
      type: string
      title: Run Type Filter
      description: |-
        Specifies the available values for the run type filter. Allowed values:
        `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
    ApplicationAssetSelectionFilterValues:
      type: object
      title: Application Asset Selection Filter Values
      description: Defines the set of values used to evaluate the asset selection filter.
      required:
      - values
      properties:
        values:
          type: object
          description: Container for filter values used to match application assets.
          properties:
            orgUrl:
              type: string
              description: Organization URL used to filter assets belonging to a specific organization.
            repositoryId:
              type: string
              description: Unique identifier of the repository used to filter assets.
            projectUrl:
              type: string
              description: Project URL used to filter assets belonging to a specific project.
            orgUnifyFilter:
              type: object
              description: Defines unification rules applied at the organization level.
              required:
              - providers
              - name
              properties:
                providers:
                  "$ref": "#/components/schemas/Provider"
                name:
                  type: string
                  description: Name of the organization used for asset unification.
            projectUnifyFilter:
              type: object
              description: Defines unification rules applied at the project level.
              required:
              - providers
              - name
              properties:
                providers:
                  "$ref": "#/components/schemas/Provider"
                name:
                  type: string
                  description: Name of the project used for asset unification.
            repositoryUnifyFilter:
              type: object
              description: Defines unification rules applied at the repository level.
              required:
              - providers
              - name
              properties:
                providers:
                  "$ref": "#/components/schemas/Provider"
                name:
                  type: string
                  description: Name of the repository used for asset unification.
        filterType:
          "$ref": "#/components/schemas/FilterType"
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
    ApplicationEnrichStatus:
      enum:
      - IN_PROGRESS
      - NOT_IN_PROGRESS
      type: string
      description: Indicates whether asset enrichment is currently in progress.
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
