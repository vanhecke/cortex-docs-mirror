# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 5 of 31
## The TriggerFixPrResponse object

```yaml
components:
  schemas:
    TriggerFixPrResponse:
      properties:
        message:
          type: string
          description: Error message if the process fails.
        triggeredPrs:
          items:
            "$ref": "#/components/schemas/TriggeredPr"
          type: array
          description: Status of each issue.
        status:
          type: string
          description: Overall process status.
        remediationId:
          type: string
          description: Unique identifier to track the remediation process
        error:
          type: string
          description: " Error details if the process fails."
      required:
      - message
      - triggeredPrs
      type: object
      additionalProperties: false
    TriggeredPr:
      properties:
        issueId:
          type: string
          description: A unique identifier for issue.
        status:
          type: string
          enum:
          - triggered
          - automated_fix_not_available
          description: "PR status. Possible values:\n -`triggered`: If the PR is in triggered state.\n -`automated_fix_not_available`: If the PR is in automated_fix_not_available state. "
      required:
      - issueId
      - status
      type: object
      additionalProperties: false
```

## The TriggerFixPrPayload object

```yaml
components:
  schemas:
    TriggerFixPrPayload:
      properties:
        fixBranchName:
          type: string
          description: The branch name for the fix pull request. If not specified, a custom branch will be used.
        title:
          type: string
          description: The title for the fix pull request. If not specified, a default message will be used.
        issueIds:
          items:
            type: string
          type: array
          description: A list of unique identifiers for the issues to be fixed. Maximum 10 IDs per request.
      required:
      - issueIds
      type: object
```

## The SaveFixResult object

```yaml
components:
  schemas:
    SaveFixResult:
      properties:
        prUrl:
          type: string
          description: URL of the created pull request.
        errorMessage:
          type: string
          description: Error details if the process failed.
        remediationRepositoryId:
          type: string
          description: " Internal repository identifier."
        failureIssueIds:
          items:
            type: string
            description: Issues Ids that could not be fixed.
          type: array
        successfulIssueIds:
          items:
            type: string
            description: Issues Ids that were successfully fixed.
          type: array
      required:
      - remediationRepositoryId
      - failureIssueIds
      - successfulIssueIds
      type: object
```

## The FixStatus object

```yaml
components:
  schemas:
    FixStatus:
      properties:
        isProcessDone:
          type: boolean
          description: Indicates whether all remediation processes are complete.
        results:
          items:
            "$ref": "#/components/schemas/SaveFixResult"
          type: array
          description: " Remediation results grouped by repository."
      required:
      - isProcessDone
      - results
      type: object
    SaveFixResult:
      properties:
        prUrl:
          type: string
          description: URL of the created pull request.
        errorMessage:
          type: string
          description: Error details if the process failed.
        remediationRepositoryId:
          type: string
          description: " Internal repository identifier."
        failureIssueIds:
          items:
            type: string
            description: Issues Ids that could not be fixed.
          type: array
        successfulIssueIds:
          items:
            type: string
            description: Issues Ids that were successfully fixed.
          type: array
      required:
      - remediationRepositoryId
      - failureIssueIds
      - successfulIssueIds
      type: object
```

## The ApplicationConfigurationSettings object

```yaml
components:
  schemas:
    ApplicationConfigurationSettings:
      type: object
      properties:
        keepApplicationRefresh:
          type: boolean
          description: Indicates if the system is configured to automatically and periodically refresh the application's metadata and asset data.
        areSbomIssuesConsideredNew:
          type: boolean
          description: Indicates if findings from Software Bill of Materials (SBOM) scans are treated as brand-new issues for tracking and compliance purposes.
        sla:
          type: object
          description: Contains the Service Level Agreement (SLA) configurations, defining the resolution timeframes for various severity levels.
          properties:
            CRITICAL:
              type: object
              description: Defines the SLA target days for issues classified as CRITICAL severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            HIGH:
              type: object
              description: Defines the SLA target days for issues classified as HIGH severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            MEDIUM:
              type: object
              description: Defines the SLA target days for issues classified as MEDIUM severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            LOW:
              type: object
              description: Defines the SLA target days for issues classified as LOW severity.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
            approaching:
              type: object
              description: Defines the early warning threshold that triggers notifications before an SLA is officially breached.
              properties:
                targetDays:
                  type: integer
                  description: The number of calendar days set as the target for defining the 'approaching' window.
```

## The CrudResponse object

```yaml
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
```

## The Category object

```yaml
components:
  schemas:
    Category:
      enum:
      - Business Application
      type: string
```

## The BusinessCriticality object

```yaml
components:
  schemas:
    BusinessCriticality:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
      description: The operational importance of the asset.
```

## The CreationType object

```yaml
components:
  schemas:
    CreationType:
      enum:
      - Auto
      - Manual
      - Import
      type: string
      description: "Defines how the application asset is created.\n* `Auto` — created automatically by a system-defined criteria.\n* `Manual` — created explicitly by a user or via the public API. \n* `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update."
```

## The Compliance object

```yaml
components:
  schemas:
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
```

## The ApplicationAssetSelectionType object

```yaml
components:
  schemas:
    ApplicationAssetSelectionType:
      enum:
      - filter
      - assetIds
      type: string
      description: Method to select application assets.
```

## The ApplicationBuilderStartSection object

```yaml
components:
  schemas:
    ApplicationBuilderStartSection:
      enum:
      - code
      - run
      type: string
      description: Identifies the functional section to which the asset selection applies.
```

## The ApplicationExposure object

```yaml
components:
  schemas:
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
```

## The ApplicationStatus object

```yaml
components:
  schemas:
    ApplicationStatus:
      enum:
      - SUNSET
      - ACTIVE
      - DEMO
      - DORMANT
      - IN_DEVELOPMENT
      type: string
      description: "Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. \n\n- `ACTIVE` is the default. \n- `SUNSET` indicates the application is being phased out (issues are more tolerated).\n- `DEMO` indicates a non-production demo instance. \n- `DORMANT` indicates the application is temporarily down. \n- `IN_DEVELOPMENT` indicates the application is not yet in production."
```

## The ApplicationType object

```yaml
components:
  schemas:
    ApplicationType:
      enum:
      - SAAS
      - MOBILE
      - AI
      - DESKTOP
      - OTHER
      type: string
      description: Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
```

## The AssetSelectionValues object

```yaml
components:
  schemas:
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

## The BuildProvider object

```yaml
components:
  schemas:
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
```

## The DeployProvider object

```yaml
components:
  schemas:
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
```

## The DeploymentType object

```yaml
components:
  schemas:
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
```

## The DataClassification object

```yaml
components:
  schemas:
    DataClassification:
      enum:
      - CONFIDENTIAL
      - PUBLIC
      - HIGHLY_SENSITIVE
      - UNKNOWN
      type: string
      description: Specifies the application’s data classification.
      title: Data Classification
```

## The Provider object

```yaml
components:
  schemas:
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
```

## The CodeFilterType object

```yaml
components:
  schemas:
    CodeFilterType:
      enum:
      - REPOSITORY
      - ORGANIZATION
      - CODE
      type: string
      title: Code Filter Type
      description: Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
```

## The RunFilterType object

```yaml
components:
  schemas:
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
```

## The FilterType object

```yaml
components:
  schemas:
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
```

