# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 7 of 31
## The ImportApplicationsResponse object

```yaml
components:
  schemas:
    ImportApplicationsResponse:
      type: object
      additionalProperties: false
      description: Bulk import result, including overall status, row-level validation errors, skipped-row warnings, and the number of rows submitted for creation or update.
      properties:
        status:
          "$ref": "#/components/schemas/ImportStatus"
        errors:
          type: array
          description: Row-level validation errors (only the first 5 are reported).
          items:
            "$ref": "#/components/schemas/ImportRowError"
        errorCount:
          type: number
          format: double
          description: Total number of validation errors detected across all rows.
        warnings:
          type: array
          description: Warning details for rows skipped during the import. Each entry represents a warning code and lists all rows affected by that warning. Up to four warning entries are returned
          items:
            "$ref": "#/components/schemas/ImportRowsWarning"
        warningCount:
          type: number
          format: double
          description: Total number of rows skipped with a warning.
        rowsToProcessCount:
          type: number
          format: double
          description: Number of rows submitted to the background job for creation or update. The number of applications created can be lower because rows with criteria values that do not match existing assets are not created.
    ImportStatus:
      enum:
      - success
      - failed
      type: string
      description: The status of the request execution.
    ImportRowError:
      type: object
      additionalProperties: false
      description: An array of row-level validation errors. Returns up to five errors. An empty array indicates no errors.
      properties:
        row:
          type: number
          format: double
          description: The 1-based CSV row number where the error occurred. Global or file-level errors use -1.
        code:
          type: string
          description: A machine-readable error code describing the failure type.
        message:
          type: string
          description: Human-readable error message.
    ImportRowsWarning:
      type: object
      additionalProperties: false
      properties:
        code:
          "$ref": "#/components/schemas/ImportWarningCode"
        rows:
          type: string
          description: Affected CSV data rows, where 1 is the first row after the header. Consecutive rows are merged into ranges, for example, 2-4, 9. Up to 20 ranges are listed, followed by `and N more` when additional ranges exist.
        message:
          type: string
          description: Human-readable error message.
      description: An array of row-level validation warnings.
    ImportWarningCode:
      enum:
      - DUPLICATE_ROW_IN_FILE
      - PARTIAL_DUPLICATE_IN_FILE
      - PARTIAL_KEY_CONFLICT
      - NO_CHANGES
      type: string
      description: Indicates the reason the rows were skipped.
```

## The ImportStatus object

```yaml
components:
  schemas:
    ImportStatus:
      enum:
      - success
      - failed
      type: string
      description: The status of the request execution.
```

## The ImportRowError object

```yaml
components:
  schemas:
    ImportRowError:
      type: object
      additionalProperties: false
      description: An array of row-level validation errors. Returns up to five errors. An empty array indicates no errors.
      properties:
        row:
          type: number
          format: double
          description: The 1-based CSV row number where the error occurred. Global or file-level errors use -1.
        code:
          type: string
          description: A machine-readable error code describing the failure type.
        message:
          type: string
          description: Human-readable error message.
```

## The ImportWarningCode object

```yaml
components:
  schemas:
    ImportWarningCode:
      enum:
      - DUPLICATE_ROW_IN_FILE
      - PARTIAL_DUPLICATE_IN_FILE
      - PARTIAL_KEY_CONFLICT
      - NO_CHANGES
      type: string
      description: Indicates the reason the rows were skipped.
```

## The ImportRowsWarning object

```yaml
components:
  schemas:
    ImportRowsWarning:
      type: object
      additionalProperties: false
      properties:
        code:
          "$ref": "#/components/schemas/ImportWarningCode"
        rows:
          type: string
          description: Affected CSV data rows, where 1 is the first row after the header. Consecutive rows are merged into ranges, for example, 2-4, 9. Up to 20 ranges are listed, followed by `and N more` when additional ranges exist.
        message:
          type: string
          description: Human-readable error message.
      description: An array of row-level validation warnings.
    ImportWarningCode:
      enum:
      - DUPLICATE_ROW_IN_FILE
      - PARTIAL_DUPLICATE_IN_FILE
      - PARTIAL_KEY_CONFLICT
      - NO_CHANGES
      type: string
      description: Indicates the reason the rows were skipped.
```

## The ApplicationAssetSelectionFilterValues object

```yaml
components:
  schemas:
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
```

## The ApplicationAssetSelectionFilter object

```yaml
components:
  schemas:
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

## The ManualAndRunCriteriaApplicationAssetSelectionFilter object

```yaml
components:
  schemas:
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
```

