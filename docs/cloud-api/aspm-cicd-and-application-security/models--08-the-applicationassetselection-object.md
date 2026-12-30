# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 8 of 31
## The ApplicationAssetSelection object

```yaml
components:
  schemas:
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

