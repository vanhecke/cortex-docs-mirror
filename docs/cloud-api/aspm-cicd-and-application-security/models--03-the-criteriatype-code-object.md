# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 3 of 31
## The CriteriaType.Code object

```yaml
components:
  schemas:
    CriteriaType.Code:
      enum:
      - code
      type: string
      description: Criteria Type.
```

## The CriteriaDTOCloud object

```yaml
components:
  schemas:
    CriteriaDTOCloud:
      type: object
      additionalProperties: false
      required:
      - id
      - name
      - creationMethod
      - createdBy
      - createdAt
      - type
      - config
      properties:
        id:
          type: string
          description: Unique Id of the criteria.
        name:
          type: string
          description: Unique name of the criteria.
        description:
          type: string
          description: Criteria description.
        creationMethod:
          "$ref": "#/components/schemas/CriteriaCreationMethod"
        createdBy:
          type: string
          description: Owner of the criteria.
        createdAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was created.
        lastUpdated:
          type: string
          format: date-time
          description: Timestamp when the criteria was updated.
        deletedAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was deleted.
        metadata:
          "$ref": "#/components/schemas/CriteriaMetadata"
        type:
          "$ref": "#/components/schemas/CriteriaType.Cloud"
        config:
          "$ref": "#/components/schemas/CloudCriteriaConfig"
      description: Cloud Criteria details.
      title: Cloud Criteria
    CriteriaCreationMethod:
      enum:
      - manual
      - automatic
      type: string
      description: |-
        Creation method for the criteria. Possible values:
         -`manual`: For the criteria created manually.
         -`automatic`: Criteria that are automatically created.
    CriteriaMetadata:
      type: object
      additionalProperties: false
      description: Additional metadata for the criteria.
      properties:
        applicationCount:
          type: number
          format: double
          description: The number of associated applications.
        assetCount:
          type: number
          format: double
          description: The number of associated assets.
        refreshStatus:
          "$ref": "#/components/schemas/RefreshStatus"
        deletedFromUai:
          type: boolean
          description: Indicates whether the resource has been deleted from UAI.
    RefreshStatus:
      enum:
      - in_progress
      - done
      type: string
      description: The current refresh status.
    CriteriaType.Cloud:
      enum:
      - cloud
      type: string
      description: Criteria Type. Allowed values - `cloud`.
    CloudCriteriaConfig:
      type: object
      additionalProperties: false
      required:
      - criteriaDefinitions
      - applicationMetaData
      properties:
        unifyWithinProvider:
          type: boolean
          description: Repositories with the same name at the selected group-by level (org, project, or repository) are consolidated into a single application within the selected provider.
        unifyAcrossProviders:
          type: boolean
          description: If multiple applications share the same name at the chosen group-by level (org, project, or repository), they are merged across providers to form a single unified application.
        criteriaDefinitions:
          type: array
          items:
            "$ref": "#/components/schemas/CriteriaDefinition"
        criteriaPrettyName:
          type: string
          description: A human-readable name for the criteria.
        criteriaPrettyNameTags:
          type: array
          description: Tags associated with the criteria name.
          items: {}
        applicationMetaData:
          "$ref": "#/components/schemas/ApplicationMetadataCloud"
      title: Cloud Criteria
    CriteriaDefinition:
      properties:
        type:
          "$ref": "#/components/schemas/CriteriaDefinitionType"
        provider:
          "$ref": "#/components/schemas/SectionProvider"
        tagKeys:
          items:
            type: string
          type: array
      required:
      - type
      - provider
      type: object
      additionalProperties: false
    CriteriaDefinitionType:
      enum:
      - tags
      - organization
      - project
      - repository
      type: string
    SectionProvider:
      anyOf:
      - "$ref": "#/components/schemas/CodeProvider"
      - "$ref": "#/components/schemas/RunProvider"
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
    ApplicationMetadataCloud:
      properties:
        applicationNameSourceTags:
          type: string
          description: |-
            Identifies the application name. If multiple values are found, the three most frequent ones are concatenated (for example, infra_bank_pay).
             If matching tag is not found, the application name is automatically generated by the system.
        businessCriticalitySourceTags:
          type: string
          description: Maps the business criticality level (Critical, High, Medium, or Low). If multiple values are present, the highest severity level is applied. The default value is Medium.
        businessOwnerSourceTags:
          items:
            type: string
            description: Specifies the application owner. If multiple values are present, they are concatenated and separated by commas.
          type: array
        businessUnitSourceTags:
          type: string
          description: Maps the tag key to the Business Unit. If multiple values are available, a comma-separated string containing the top five most frequent values is shown.
      type: object
      additionalProperties: false
```

## The CriteriaDTO object

```yaml
components:
  schemas:
    CriteriaDTO:
      anyOf:
      - "$ref": "#/components/schemas/CriteriaDTOCode"
      - "$ref": "#/components/schemas/CriteriaDTOCloud"
    CriteriaDTOCode:
      type: object
      additionalProperties: false
      description: Code Criteria details.
      title: Code Criteria
      required:
      - id
      - name
      - creationMethod
      - createdBy
      - createdAt
      - type
      - config
      properties:
        id:
          type: string
          description: Unique Id of the criteria.
        name:
          type: string
          description: Unique name of the criteria.
        description:
          type: string
          description: Criteria description.
        creationMethod:
          "$ref": "#/components/schemas/CriteriaCreationMethod"
        createdBy:
          type: string
          description: Owner of the criteria.
        createdAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was created.
        lastUpdated:
          type: string
          format: date-time
          description: Timestamp when the criteria was updated.
        deletedAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was deleted.
        metadata:
          "$ref": "#/components/schemas/CriteriaMetadata"
        type:
          "$ref": "#/components/schemas/CriteriaType.Code"
        config:
          "$ref": "#/components/schemas/CodeCriteriaConfig"
    CriteriaCreationMethod:
      enum:
      - manual
      - automatic
      type: string
      description: |-
        Creation method for the criteria. Possible values:
         -`manual`: For the criteria created manually.
         -`automatic`: Criteria that are automatically created.
    CriteriaMetadata:
      type: object
      additionalProperties: false
      description: Additional metadata for the criteria.
      properties:
        applicationCount:
          type: number
          format: double
          description: The number of associated applications.
        assetCount:
          type: number
          format: double
          description: The number of associated assets.
        refreshStatus:
          "$ref": "#/components/schemas/RefreshStatus"
        deletedFromUai:
          type: boolean
          description: Indicates whether the resource has been deleted from UAI.
    RefreshStatus:
      enum:
      - in_progress
      - done
      type: string
      description: The current refresh status.
    CriteriaType.Code:
      enum:
      - code
      type: string
      description: Criteria Type.
    CodeCriteriaConfig:
      type: object
      additionalProperties: false
      required:
      - criteriaDefinitions
      - applicationMetaData
      properties:
        unifyWithinProvider:
          type: boolean
          description: Repositories with the same name at the selected group-by level (org, project, or repository) are consolidated into a single application within the selected provider.
        unifyAcrossProviders:
          type: boolean
          description: If multiple applications share the same name at the chosen group-by level (org, project, or repository), they are merged across providers to form a single unified application.
        criteriaDefinitions:
          type: array
          items:
            "$ref": "#/components/schemas/CriteriaDefinition"
        criteriaPrettyName:
          type: string
          description: A human-readable name for the criteria.
        criteriaPrettyNameTags:
          type: array
          description: Tags associated with the criteria name.
          items:
            type: string
        applicationMetaData:
          "$ref": "#/components/schemas/ApplicationMetadataCode"
      title: Code Criteria
    CriteriaDefinition:
      properties:
        type:
          "$ref": "#/components/schemas/CriteriaDefinitionType"
        provider:
          "$ref": "#/components/schemas/SectionProvider"
        tagKeys:
          items:
            type: string
          type: array
      required:
      - type
      - provider
      type: object
      additionalProperties: false
    CriteriaDefinitionType:
      enum:
      - tags
      - organization
      - project
      - repository
      type: string
    SectionProvider:
      anyOf:
      - "$ref": "#/components/schemas/CodeProvider"
      - "$ref": "#/components/schemas/RunProvider"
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
    ApplicationMetadataCode:
      type: object
      additionalProperties: false
      required:
      - businessOwner
      - businessCriticality
      - exposedToInternetOverride
      properties:
        businessOwner:
          "$ref": "#/components/schemas/BusinessOwnerMetaData"
        businessCriticality:
          "$ref": "#/components/schemas/BusinessCriticality"
        exposedToInternetOverride:
          type: boolean
          description: Whether the asset is exposed to the internet.
    BusinessOwnerMetaData:
      enum:
      - none
      - organizationOwner
      - projectOwner
      - repositoryOwner
      type: string
      description: The metadata of the business owner.
    BusinessCriticality:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
      description: The operational importance of the asset.
    CriteriaDTOCloud:
      type: object
      additionalProperties: false
      required:
      - id
      - name
      - creationMethod
      - createdBy
      - createdAt
      - type
      - config
      properties:
        id:
          type: string
          description: Unique Id of the criteria.
        name:
          type: string
          description: Unique name of the criteria.
        description:
          type: string
          description: Criteria description.
        creationMethod:
          "$ref": "#/components/schemas/CriteriaCreationMethod"
        createdBy:
          type: string
          description: Owner of the criteria.
        createdAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was created.
        lastUpdated:
          type: string
          format: date-time
          description: Timestamp when the criteria was updated.
        deletedAt:
          type: string
          format: date-time
          description: Timestamp when the criteria was deleted.
        metadata:
          "$ref": "#/components/schemas/CriteriaMetadata"
        type:
          "$ref": "#/components/schemas/CriteriaType.Cloud"
        config:
          "$ref": "#/components/schemas/CloudCriteriaConfig"
      description: Cloud Criteria details.
      title: Cloud Criteria
    CriteriaType.Cloud:
      enum:
      - cloud
      type: string
      description: Criteria Type. Allowed values - `cloud`.
    CloudCriteriaConfig:
      type: object
      additionalProperties: false
      required:
      - criteriaDefinitions
      - applicationMetaData
      properties:
        unifyWithinProvider:
          type: boolean
          description: Repositories with the same name at the selected group-by level (org, project, or repository) are consolidated into a single application within the selected provider.
        unifyAcrossProviders:
          type: boolean
          description: If multiple applications share the same name at the chosen group-by level (org, project, or repository), they are merged across providers to form a single unified application.
        criteriaDefinitions:
          type: array
          items:
            "$ref": "#/components/schemas/CriteriaDefinition"
        criteriaPrettyName:
          type: string
          description: A human-readable name for the criteria.
        criteriaPrettyNameTags:
          type: array
          description: Tags associated with the criteria name.
          items: {}
        applicationMetaData:
          "$ref": "#/components/schemas/ApplicationMetadataCloud"
      title: Cloud Criteria
    ApplicationMetadataCloud:
      properties:
        applicationNameSourceTags:
          type: string
          description: |-
            Identifies the application name. If multiple values are found, the three most frequent ones are concatenated (for example, infra_bank_pay).
             If matching tag is not found, the application name is automatically generated by the system.
        businessCriticalitySourceTags:
          type: string
          description: Maps the business criticality level (Critical, High, Medium, or Low). If multiple values are present, the highest severity level is applied. The default value is Medium.
        businessOwnerSourceTags:
          items:
            type: string
            description: Specifies the application owner. If multiple values are present, they are concatenated and separated by commas.
          type: array
        businessUnitSourceTags:
          type: string
          description: Maps the tag key to the Business Unit. If multiple values are available, a comma-separated string containing the top five most frequent values is shown.
      type: object
      additionalProperties: false
```

