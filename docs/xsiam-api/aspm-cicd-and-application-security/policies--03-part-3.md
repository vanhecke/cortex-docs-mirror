# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 3 of 10
```yaml
security: []
paths:
  "/public_api/appsec/v1/policies":
    get:
      operationId: GetPolicies
      responses:
        '200':
          description: OK. An array of policies. The array is empty when no policy matches the filters.
          content:
            application/json:
              schema:
                type: array
                items:
                  "$ref": "#/components/schemas/PublicPolicy"
        '401':
          description: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
        '422':
          description: Unprocessable Entity. A query parameter has an invalid value.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
      parameters:
      - schema:
          type: array
          items:
            "$ref": "#/components/schemas/FindingType"
        in: query
        description: Type of security finding that the policy targets.
        name: findingTypes
        required: false
      - schema:
          type: array
          items:
            "$ref": "#/components/schemas/UnifiedAction"
        in: query
        name: actions
        description: Filter policies by action types
        required: false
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
      - schema:
          "$ref": "#/components/schemas/PolicyStatus"
        in: query
        name: status
        description: Filter policies by status
        required: false
      - schema:
          type: array
          items:
            "$ref": "#/components/schemas/Trigger"
        in: query
        name: triggers
        description: Filter policies by trigger types
        required: false
      - schema:
          type: boolean
        in: query
        name: isCustom
        description: Filter by custom policies (`true`) or system-provided policies (`false`)
      tags:
      - Policies
      summary: List AppSec policies
      description: |-
        Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.

        To pass several values for `findingTypes`, `actions`, or `triggers`, repeat the parameter (for example, `triggers=pr&triggers=cicd`). Comma-separated values are not supported.

        **Required role:** Any role with AppSec Policies (`app_sec_policies_view`) set to View.

        **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.
components:
  schemas:
    PublicPolicy:
      properties:
        relatedDetectionRules:
          items:
            type: string
          type: array
          description: Detection rules related to the policy. Derived from `conditions`; you normally do not set it.
        name:
          type: string
          description: Name of the policy. It must be unique.
        conditions:
          allOf:
          - "$ref": "#/components/schemas/CortexCondition"
          description: Conditions that select the findings the policy applies to. Every clause must include a `Finding Type` field.
        scope:
          allOf:
          - "$ref": "#/components/schemas/CortexCondition"
          description: Scope that selects the assets the policy applies to, such as repositories, applications and asset groups.
        triggers:
          allOf:
          - "$ref": "#/components/schemas/AppsecPolicyTriggersandActions"
          description: The scan stages at which the policy is evaluated, and the actions taken at each stage.
        description:
          type: string
          description: Description of the policy.
        assetGroupIds:
          items:
            type: number
            format: double
          type: array
          description: IDs of the asset groups the policy applies to. When empty, the policy applies to all asset groups.
        onlyApplyToAiScanner:
          type: boolean
          description: When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
        suggestionId:
          type: string
          description: ID of the policy suggestion this policy was created from.
        exceptionIds:
          items:
            type: string
          type: array
          description: IDs of the policy exceptions bound to this policy.
        createdBy:
          type: string
          description: User or API key that created the policy.
        dateCreated:
          type: string
          description: Date and time the policy was created.
        dateDeleted:
          type: string
          description: The date and time when the policy was deleted
        dateModified:
          type: string
          description: Date and time the policy was last modified.
        deletedBy:
          type: string
          description: User or API key that deleted the policy.
        id:
          type: string
          description: Unique identifier (UUID) of the policy.
        isClonable:
          type: boolean
          description: Whether the policy can be cloned in the console.
        isCustom:
          type: boolean
          description: "`true` for a custom policy; `false` for an out-of-the-box policy. Only custom policies can be updated or deleted."
        isEditable:
          type: boolean
          description: Whether the policy can be edited in the console.
        lastTriggered:
          type: string
          description: Date and time the policy was last triggered.
        modifiedBy:
          type: string
          description: User or API key that last modified the policy.
        overrideIssueSeverity:
          allOf:
          - "$ref": "#/components/schemas/PolicyOverrideIssueSeverity"
          description: Severity assigned to issues created by this policy, replacing the finding severity.
        policyType:
          type: string
          description: Category of the policy, such as `code_image_scanners` or `cicd_configuration_scanners`.
        scopeFields:
          allOf:
          - "$ref": "#/components/schemas/ScopeFieldsDefinition"
          description: The scope fields that can be used in the policy scope.
        status:
          allOf:
          - "$ref": "#/components/schemas/PolicyStatus"
          description: Whether the policy is enabled or disabled.
        suggestionHash:
          type: string
          description: Identifier of the policy suggestion this policy was created from.
        version:
          type: number
          format: double
          description: Version of the policy. It increases by one with each update.
      required:
      - relatedDetectionRules
      - name
      - conditions
      - scope
      - triggers
      - exceptionIds
      - createdBy
      - id
      - isCustom
      - status
      - version
      type: object
      description: A policy as returned by the API.
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
    AppsecPolicyTriggersandActions:
      title: AppsecPolicyTriggersandActions
      type: object
      description: Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
      required:
      - cicd
      - ciImage
      - ide
      - imageRegistry
      - periodic
      - pr
      - preReceive
      properties:
        cicd:
          type: object
          description: Configuration for the CI Code  trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI/CD pipeline.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Code Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        ciImage:
          type: object
          description: Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI image.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI image in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Image Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        ide:
          type: object
          description: Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy is triggered in the IDE. All actions are required.
              required:
              - reportIde
              properties:
                reportIde:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report in the IDE.
            isEnabled:
              type: boolean
              description: Indicates whether the IDE Scan trigger is enabled.
        imageRegistry:
          type: object
          description: Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the Registry Image Scan trigger is enabled.
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        periodic:
          type: object
          minProperties: 1
          maxProperties: 3
          description: Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              minProperties: 1
              maxProperties: 2
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              default: true
              description: Indicates whether the Periodic Scan trigger is enabled.
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        pr:
          type: object
          description: Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPr
              - reportIssue
              - reportPrComment
              properties:
                blockPr:
                  type: boolean
                  description: Indicates if triggering the policy should block the pull request.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
                reportPrComment:
                  type: boolean
                  description: Indicates if triggering the policy should create comments on the pull request.
            isEnabled:
              type: boolean
              description: Indicates whether the PR Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              nullable: true
        preReceive:
          type: object
          description: Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPreReceive
              - reportPreReceive
              properties:
                blockPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should block the push at the Git pre-receive hook.
                reportPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
            isEnabled:
              type: boolean
              description: Indicates whether the pre-receive trigger is enabled.
              default: true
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
    PolicyStatus:
      description: Current status of the policy.
      enum:
      - disabled
      - enabled
      type: string
      default: enabled
    ValidationErrorResponse:
      type: object
      required:
      - errorCode
      - message
      - details
      properties:
        errorCode:
          type: string
          enum:
          - ValidateError
          description: Always `ValidateError`.
        message:
          type: string
          description: Always `Validation Failed`.
        details:
          type: object
          additionalProperties:
            type: object
            properties:
              message:
                type: string
              value: {}
          description: The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
      description: Error returned when the request does not match the schema.
      additionalProperties: false
    FindingType:
      enum:
      - CICD_RISKS
      - VULNERABILITY
      - SECRETS
      - IAC_MISCONFIGURATION
      - CODE_WEAKNESS
      - LICENSES
      - OPERATIONAL_RISK
      - MALWARE
      - MALICIOUS_PACKAGE
      - DRIFT
      - ATTESTATION
      - IMAGE_MISCONFIGURATIONS
      - DAST
      type: string
      description: |-
        Type of security finding that a policy or an exception applies to.
        - `CICD_RISKS` — CI/CD pipeline misconfigurations and risks.
        - `VULNERABILITY` — Known vulnerabilities (CVEs) in software packages.
        - `SECRETS` — Hard-coded secrets such as keys and tokens.
        - `IAC_MISCONFIGURATION` — Misconfigurations in infrastructure-as-code templates.
        - `CODE_WEAKNESS` — Weaknesses in source code (SAST).
        - `LICENSES` — Open-source license violations.
        - `OPERATIONAL_RISK` — Operational risks of software packages, such as unmaintained or deprecated packages.
        - `MALWARE` — Malware detected in files or images.
        - `MALICIOUS_PACKAGE` — Packages identified as malicious.
        - `DRIFT` — Differences between infrastructure-as-code and the deployed cloud resources.
        - `ATTESTATION` — Software supply chain attestation findings.
        - `IMAGE_MISCONFIGURATIONS` — Misconfigurations in container images.
        - `DAST` — Findings from dynamic application security testing.
    UnifiedAction:
      description: |-
        Action that a policy takes when it is triggered.
        - `blockCiImage` — Block a CI image.
        - `blockCicd` — Block a CI/CD pipeline.
        - `blockPr` — Block a pull request.
        - `blockPreReceive` — Block a push at the Git pre-receive hook.
        - `reportCicd` — Soft-fail a CI/CD pipeline or CI image.
        - `reportIde` — Show a report in the IDE.
        - `reportIssue` — Create an issue.
        - `reportPrComment` — Comment on a pull request.
        - `reportPreReceive` — Show a report at the Git pre-receive hook.
      enum:
      - blockCiImage
      - blockCicd
      - blockPr
      - blockPreReceive
      - reportCicd
      - reportIde
      - reportIssue
      - reportPrComment
      - reportPreReceive
      type: string
    Trigger:
      enum:
      - periodic
      - cicd
      - pr
      - ciImage
      - imageRegistry
      - ide
      - preReceive
      type: string
      description: |-
        Scan stage at which a policy is evaluated.
        - `periodic` — Periodic repository scans.
        - `cicd` — CI/CD pipeline scans.
        - `pr` — Pull request scans.
        - `ciImage` — CI image scans.
        - `imageRegistry` — Image registry scans.
        - `ide` — Scans in the developer's IDE.
        - `preReceive` — Git pre-receive hook checks on pushes.
```
