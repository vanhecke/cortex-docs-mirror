# Criteria

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Criteria
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/criteria
Part: 4 of 4
## Create a Criteria

> Creates a Criteria based on the provided details.\
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/application/criteria":
    post:
      operationId: CreateCriteria
      summary: Create a Criteria
      description: |
        Creates a Criteria based on the provided details.

        > #### Required license:
        >
        > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      tags:
      - Criteria
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CreateCriteriaResponse"
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        required: true
        description: "{api_key}"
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
              "$ref": "#/components/schemas/CreateCriteriaRequest"
components:
  schemas:
    CreateCriteriaResponse:
      properties:
        id:
          type: string
          description: Unique Id of the criteria.
        name:
          type: string
          description: Unique name of the criteria.
      required:
      - id
      - name
      type: object
      additionalProperties: false
    CreateCriteriaRequest:
      type: object
      additionalProperties: false
      description: Creates a new criteria object.
      title: CreateCriteriaRequest
      required:
      - name
      - type
      - config
      properties:
        name:
          type: string
          description: Unique name for the criteria.
        description:
          type: string
          description: Optional description for the criteria.
        type:
          "$ref": "#/components/schemas/CriteriaType.Cloud"
        config:
          anyOf:
          - "$ref": "#/components/schemas/CodeCriteriaConfig"
          - "$ref": "#/components/schemas/CloudCriteriaConfig"
    CriteriaType.Cloud:
      enum:
      - cloud
      type: string
      description: Criteria Type. Allowed values - `cloud`.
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
