# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 16 of 31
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

## The PublicScanRepositoryInput object

```yaml
components:
  schemas:
    PublicScanRepositoryInput:
      properties:
        branchName:
          type: string
      type: object
      additionalProperties: false
      title: ''
```

## The Record_string.number_ object

```yaml
components:
  schemas:
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
```

## The ResolutionReason object

```yaml
components:
  schemas:
    ResolutionReason:
      enum:
      - Resolved - Known Issue
      - Resolved - Duplicate Incident
      - Resolved - False Positive
      - Resolved - Other
      - Resolved - True Positive
      - Resolved - Security Testing
      - Resolved - Dismissed
      - Resolved - Fixed
      - Resolved - Auto Resolve
      - Resolved - Threat Handled
      type: string
```

## The ResolutionStatus object

```yaml
components:
  schemas:
    ResolutionStatus:
      enum:
      - New
      - Under Investigation
      - Resolved
      type: string
```

## The ScanFailureResponse object

```yaml
components:
  schemas:
    ScanFailureResponse:
      properties:
        err_msg:
          type: string
        metadata:
          properties: {}
          additionalProperties: {}
          type: object
      required:
      - err_msg
      - metadata
      type: object
      additionalProperties: false
```

## The ScanFindingsResponse object

```yaml
components:
  schemas:
    ScanFindingsResponse:
      properties:
        scan_source:
          "$ref": "#/components/schemas/ScanType"
        git_user:
          type: string
        first_hash_time:
          type: string
        first_hash:
          type: string
        platform_id:
          type: string
        branch:
          type: string
        detection_method:
          "$ref": "#/components/schemas/DetectionMethod"
        file_path:
          type: string
        description:
          type: string
        last_observed:
          type: string
        first_observed:
          type: string
        suppression_type:
          "$ref": "#/components/schemas/SuppressionType"
        data_source:
          "$ref": "#/components/schemas/DataSource"
        name:
          type: string
        category:
          type: string
        asset_id:
          type: string
        asset_name:
          type: string
        severity:
          "$ref": "#/components/schemas/SeverityEnum"
        scan_id:
          type: string
        issue_name:
          type: string
      required:
      - scan_source
      - git_user
      - first_hash_time
      - first_hash
      - platform_id
      - branch
      - detection_method
      - file_path
      - description
      - last_observed
      - first_observed
      - suppression_type
      - data_source
      - name
      - category
      - asset_id
      - asset_name
      - severity
      - scan_id
      - issue_name
      type: object
    ScanType:
      enum:
      - pr
      - cicd
      - periodic
      type: string
    DetectionMethod:
      enum:
      - Secrets Security
      - Attack Path
      - Cve Security
      - Operational Risk Security
      - License Security
      - IaC Security
      - CIEM Scanner
      - API Traffic Monitor
      - API Posture Scanner
      - CLI Scanner
      - Agentless Disk Scanner
      - Kubernetes Scanner
      - Compute Policy
      - CSPM Scanner
      type: string
    SuppressionType:
      enum:
      - Inline
      type: string
    DataSource:
      enum:
      - GitHub
      - GitLab
      - Bitbucket
      - Azure Repos
      - Bitbucket Server
      - Bitbucket DataCenter
      - GitLab Dedicated
      - GitHub Enterprise
      - GitLab Self-Managed
      - Aws Code Commit
      type: string
    SeverityEnum:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
```

## The ScanHealthEnum object

```yaml
components:
  schemas:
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

## The ScanIssuesResponse object

```yaml
components:
  schemas:
    ScanIssuesResponse:
      properties:
        resolution_comment:
          type: string
        resolution_reason:
          "$ref": "#/components/schemas/ResolutionReason"
        resolution_status:
          "$ref": "#/components/schemas/ResolutionStatus"
        assignee:
          type: string
        branch:
          type: string
        run_id:
          type: string
        pull_request_id:
          type: string
        repo_id:
          type: string
        created:
          type: string
        file_path:
          type: string
        asset_name:
          type: string
        detection_method:
          "$ref": "#/components/schemas/DetectionMethod"
        alert_name:
          type: string
        severity:
          "$ref": "#/components/schemas/SeverityEnum"
        scan_id:
          type: string
        issue_id:
          type: string
      required:
      - resolution_comment
      - resolution_reason
      - resolution_status
      - assignee
      - branch
      - run_id
      - pull_request_id
      - repo_id
      - created
      - file_path
      - asset_name
      - detection_method
      - alert_name
      - severity
      - scan_id
      - issue_id
      type: object
    ResolutionReason:
      enum:
      - Resolved - Known Issue
      - Resolved - Duplicate Incident
      - Resolved - False Positive
      - Resolved - Other
      - Resolved - True Positive
      - Resolved - Security Testing
      - Resolved - Dismissed
      - Resolved - Fixed
      - Resolved - Auto Resolve
      - Resolved - Threat Handled
      type: string
    ResolutionStatus:
      enum:
      - New
      - Under Investigation
      - Resolved
      type: string
    DetectionMethod:
      enum:
      - Secrets Security
      - Attack Path
      - Cve Security
      - Operational Risk Security
      - License Security
      - IaC Security
      - CIEM Scanner
      - API Traffic Monitor
      - API Posture Scanner
      - CLI Scanner
      - Agentless Disk Scanner
      - Kubernetes Scanner
      - Compute Policy
      - CSPM Scanner
      type: string
    SeverityEnum:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
```

## The ScanRepositorySuccessResponse object

```yaml
components:
  schemas:
    ScanRepositorySuccessResponse:
      properties:
        metadata:
          properties:
            scan_id:
              type: string
          required:
          - scan_id
          type: object
      required:
      - metadata
      type: object
      additionalProperties: false
```

## The ScanStatus object

```yaml
components:
  schemas:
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
```

