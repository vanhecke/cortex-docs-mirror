# Applications

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Applications
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/applications
Part: 4 of 9
## Create an application

> Creates a new application asset based on the provided details, such as name, criticality, and asset selection.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application":
    post:
      operationId: CreateApplication
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CrudResponse"
          headers: {}
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Displays the error code.
                  message:
                    type: string
                    description: Displays the error message.
        '409':
          description: |+
            Conflict. Occurs when an application with the specified name already exists.

            **Resolution**

            Provide a unique name for the application.

          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Displays the error code.
                  message:
                    type: string
                    description: Displays the error message.
        '500':
          description: |
            Internal Server Error. Occurs when the server encounters an unexpected condition that prevents it from fulfilling the request.

            **Resolution**

            This is a server-side issue. No action is required from you. If the problem persists, try again later.
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    default: InternalServerError
                  message:
                    type: string
                    default: Internal Server Error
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
              "$ref": "#/components/schemas/CreateApplicationRequest"
      summary: Create an application
      tags:
      - Applications
      description: |-
        Creates a new application asset based on the provided details, such as name, criticality, and asset selection.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    CrudResponse:
      type: object
      additionalProperties: false
      properties:
        status:
          type: boolean
          description: |-
            Displays the status of the application.

            `status: true` indicates that the update was successful. `status: false` indicates that the request was a no-op because no updatable fields were supplied.
          default: true
        applicationId:
          type: string
          description: Displays the Asset ID of the application.
        errorMessage:
          type: string
          description: Human-readable error detail. Present only when the operation did not succeed.
    CreateApplicationRequest:
      properties:
        businessCriticality:
          "$ref": "#/components/schemas/BusinessCriticality"
        businessUnit:
          type: string
          description: Business unit responsible for the asset.
        description:
          type: string
          description: Description providing additional details about the application.
        compliance:
          items:
            "$ref": "#/components/schemas/Compliance"
          type: array
        businessOwner:
          items:
            type: string
          type: array
          description: Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
        status:
          "$ref": "#/components/schemas/ApplicationStatus"
        type:
          items:
            "$ref": "#/components/schemas/ApplicationType"
          type: array
        deploymentType:
          items:
            "$ref": "#/components/schemas/DeploymentType"
          type: array
        dataClassification:
          "$ref": "#/components/schemas/DataClassification"
        applicationExposure:
          "$ref": "#/components/schemas/ApplicationExposure"
        vpEngOwners:
          items:
            type: string
          type: array
          description: Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
        securityChampionOwners:
          items:
            type: string
          type: array
          description: Security champion(s) responsible for the application. Each value is a user email address or team identifier.
        devopsItOwners:
          items:
            type: string
          type: array
          description: DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
        notificationLink:
          type: string
          description: External link to the application's notification channel, such as a Slack or Microsoft Teams channel.
        ticketingLink:
          type: string
          description: External ticketing or project management link for the application, such as a Jira project.
        tags:
          type: object
          description: Free-form key/value labels. Maximum of 7 tags per application.
        name:
          type: string
          description: Name of the Business Application.
        category:
          "$ref": "#/components/schemas/Category"
        creationType:
          "$ref": "#/components/schemas/CreationType"
        assetSelection:
          "$ref": "#/components/schemas/ApplicationAssetSelection"
      required:
      - name
      - creationType
      - assetSelection
      type: object
      additionalProperties: false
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
    Category:
      enum:
      - Business Application
      type: string
    CreationType:
      enum:
      - Auto
      - Manual
      - Import
      type: string
      description: "Defines how the application asset is created.\n* `Auto` — created automatically by a system-defined criteria.\n* `Manual` — created explicitly by a user or via the public API. \n* `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update."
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
```

## Get an application

> Retrieves the metadata for a specific Business Application asset using its unique ID.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

