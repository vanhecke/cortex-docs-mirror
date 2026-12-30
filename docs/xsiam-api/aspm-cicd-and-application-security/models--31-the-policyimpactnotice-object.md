# Models

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/models
Part: 31 of 31
## The PolicyImpactNotice object

```yaml
components:
  schemas:
    PolicyImpactNotice:
      properties:
        message:
          type: string
          description: Human-readable summary of the action and its effect on open issues. When `estimate_only` is `true` the message states that the policy was not changed.
        estimated_issues_count:
          type: number
          format: double
          nullable: true
          description: Estimated number of open issues that are affected. `null` when the number cannot be computed; the disable or delete still succeeds.
        estimate_only:
          type: boolean
          description: "`true` when the request was an estimate (`estimateIssuesImpactOnly=true`) and the policy was not changed; `false` when the change was applied."
      required:
      - message
      - estimated_issues_count
      - estimate_only
      type: object
      additionalProperties: false
      description: Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
```

## The PolicyOverrideIssueSeverity object

```yaml
components:
  schemas:
    PolicyOverrideIssueSeverity:
      description: |-
        Severity to assign to issues that a policy creates.
        - `Critical` — Critical severity.
        - `High` — High severity.
        - `Low` — Low severity.
        - `Medium` — Medium severity.
      enum:
      - Critical
      - High
      - Low
      - Medium
      type: string
```

## The ApplicationsScopeField object

```yaml
components:
  schemas:
    ApplicationsScopeField:
      enum:
      - application_business_criticality
      - application_business_owner
      - application_business_unit
      type: string
      description: |-
        Scope field that selects assets by application attributes.
        - `application_business_criticality` — Business criticality of the application.
        - `application_business_owner` — Business owner of the application.
        - `application_business_unit` — Business unit of the application.
```

## The CICDOnlyScopeField object

```yaml
components:
  schemas:
    CICDOnlyScopeField:
      enum:
      - cicd_instance_id
      - cicd_instance_name
      - cicd_pipeline_id
      - cicd_pipeline_name
      - collaborator_email
      - collaborator_inactive_days
      - collaborator_mfa_enabled
      - collaborator_name
      - repository_organization
      - repository_organization_name
      type: string
      description: |-
        Scope field that applies only to CI/CD related assets.
        - `cicd_instance_id` — ID of the CI/CD instance.
        - `cicd_instance_name` — Name of the CI/CD instance.
        - `cicd_pipeline_id` — ID of the CI/CD pipeline.
        - `cicd_pipeline_name` — Name of the CI/CD pipeline.
        - `collaborator_email` — Email address of the collaborator.
        - `collaborator_inactive_days` — Number of days the collaborator has been inactive.
        - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled.
        - `collaborator_name` — Name of the collaborator.
        - `repository_organization` — ID of the repository organization.
        - `repository_organization_name` — Name of the repository organization.
```

## The CodeOnlyScopeField object

```yaml
components:
  schemas:
    CodeOnlyScopeField:
      enum:
      - has_access_sensitive_data
      - has_deployed_assets
      - has_internet_exposed
      - has_leverage_privileged_capabilities
      - image_names
      - repository_labels
      - source_branch
      type: string
      description: |-
        Scope field that applies only to code repository assets.
        - `has_access_sensitive_data` — Whether the repository has access to sensitive data.
        - `has_deployed_assets` — Whether the repository has deployed assets.
        - `has_internet_exposed` — Whether the repository is internet exposed.
        - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities.
        - `image_names` — Names of the images built from the repository.
        - `repository_labels` — Labels assigned to the repository.
        - `source_branch` — Source branch of the scan.
```

## The CommonScopeField object

```yaml
components:
  schemas:
    CommonScopeField:
      enum:
      - asset_tags
      - asset_type_id
      - business_application_names
      - category
      - is_public_repository
      - repository_id
      - repository_name
      - repository_provider
      - xdm__asset__tags
      type: string
      description: |-
        Scope field that applies to both code and CI/CD assets.
        - `asset_tags` — Tags assigned to the asset.
        - `asset_type_id` — Type of the asset.
        - `business_application_names` — Names of the business applications the asset belongs to.
        - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`.
        - `is_public_repository` — Whether the repository is public.
        - `repository_id` — ID of the repository.
        - `repository_name` — Name of the repository.
        - `repository_provider` — Git provider of the repository.
        - `xdm__asset__tags` — Asset tags in the Cortex data model.
```

## The DefaultScopeField object

```yaml
components:
  schemas:
    DefaultScopeField:
      enum:
      - xdm__asset__id
      - xdm__asset__name
      type: string
      description: |-
        Scope field that is available by default on every finding.
        - `xdm__asset__id` — ID of the asset in the Cortex data model.
        - `xdm__asset__name` — Name of the asset in the Cortex data model.
```

## The DriftOnlyScopeField object

```yaml
components:
  schemas:
    DriftOnlyScopeField:
      enum:
      - cloud_account
      - cloud_region
      type: string
      description: |-
        Scope field that applies only to infrastructure-as-code drift findings.
        - `cloud_account` — Cloud account of the drifted resource.
        - `cloud_region` — Cloud region of the drifted resource.
```

## The ScopeFieldsDefinition object

```yaml
components:
  schemas:
    ScopeFieldsDefinition:
      description: The scope fields that you can use in a policy `scope`, grouped by the context they apply to.
      properties:
        applicationsScopeFields:
          items:
            "$ref": "#/components/schemas/ApplicationsScopeField"
          type: array
          description: Fields that select assets by application attributes.
        cicdOnlyScopeFields:
          items:
            "$ref": "#/components/schemas/CICDOnlyScopeField"
          type: array
          description: Fields that apply only to CI/CD related assets.
        codeOnlyScopeFields:
          items:
            "$ref": "#/components/schemas/CodeOnlyScopeField"
          type: array
          description: Fields that apply only to code repository assets.
        commonScopeFields:
          items:
            "$ref": "#/components/schemas/CommonScopeField"
          type: array
          description: Fields that apply to both code and CI/CD assets.
        defaultScopeFields:
          items:
            "$ref": "#/components/schemas/DefaultScopeField"
          type: array
          description: Fields that are available by default on every finding.
        driftOnlyScopeFields:
          items:
            "$ref": "#/components/schemas/DriftOnlyScopeField"
          type: array
          description: Fields that apply only to infrastructure-as-code drift findings.
      required:
      - applicationsScopeFields
      - cicdOnlyScopeFields
      - codeOnlyScopeFields
      - commonScopeFields
      - defaultScopeFields
      - driftOnlyScopeFields
      type: object
      additionalProperties: false
    ApplicationsScopeField:
      enum:
      - application_business_criticality
      - application_business_owner
      - application_business_unit
      type: string
      description: |-
        Scope field that selects assets by application attributes.
        - `application_business_criticality` — Business criticality of the application.
        - `application_business_owner` — Business owner of the application.
        - `application_business_unit` — Business unit of the application.
    CICDOnlyScopeField:
      enum:
      - cicd_instance_id
      - cicd_instance_name
      - cicd_pipeline_id
      - cicd_pipeline_name
      - collaborator_email
      - collaborator_inactive_days
      - collaborator_mfa_enabled
      - collaborator_name
      - repository_organization
      - repository_organization_name
      type: string
      description: |-
        Scope field that applies only to CI/CD related assets.
        - `cicd_instance_id` — ID of the CI/CD instance.
        - `cicd_instance_name` — Name of the CI/CD instance.
        - `cicd_pipeline_id` — ID of the CI/CD pipeline.
        - `cicd_pipeline_name` — Name of the CI/CD pipeline.
        - `collaborator_email` — Email address of the collaborator.
        - `collaborator_inactive_days` — Number of days the collaborator has been inactive.
        - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled.
        - `collaborator_name` — Name of the collaborator.
        - `repository_organization` — ID of the repository organization.
        - `repository_organization_name` — Name of the repository organization.
    CodeOnlyScopeField:
      enum:
      - has_access_sensitive_data
      - has_deployed_assets
      - has_internet_exposed
      - has_leverage_privileged_capabilities
      - image_names
      - repository_labels
      - source_branch
      type: string
      description: |-
        Scope field that applies only to code repository assets.
        - `has_access_sensitive_data` — Whether the repository has access to sensitive data.
        - `has_deployed_assets` — Whether the repository has deployed assets.
        - `has_internet_exposed` — Whether the repository is internet exposed.
        - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities.
        - `image_names` — Names of the images built from the repository.
        - `repository_labels` — Labels assigned to the repository.
        - `source_branch` — Source branch of the scan.
    CommonScopeField:
      enum:
      - asset_tags
      - asset_type_id
      - business_application_names
      - category
      - is_public_repository
      - repository_id
      - repository_name
      - repository_provider
      - xdm__asset__tags
      type: string
      description: |-
        Scope field that applies to both code and CI/CD assets.
        - `asset_tags` — Tags assigned to the asset.
        - `asset_type_id` — Type of the asset.
        - `business_application_names` — Names of the business applications the asset belongs to.
        - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`.
        - `is_public_repository` — Whether the repository is public.
        - `repository_id` — ID of the repository.
        - `repository_name` — Name of the repository.
        - `repository_provider` — Git provider of the repository.
        - `xdm__asset__tags` — Asset tags in the Cortex data model.
    DefaultScopeField:
      enum:
      - xdm__asset__id
      - xdm__asset__name
      type: string
      description: |-
        Scope field that is available by default on every finding.
        - `xdm__asset__id` — ID of the asset in the Cortex data model.
        - `xdm__asset__name` — Name of the asset in the Cortex data model.
    DriftOnlyScopeField:
      enum:
      - cloud_account
      - cloud_region
      type: string
      description: |-
        Scope field that applies only to infrastructure-as-code drift findings.
        - `cloud_account` — Cloud account of the drifted resource.
        - `cloud_region` — Cloud region of the drifted resource.
```
