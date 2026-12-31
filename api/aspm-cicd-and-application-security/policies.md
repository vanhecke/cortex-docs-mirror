# Policies
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../cloud-workload-protection/policies.md`
src: xsiam-api/aspm-cicd-and-application-security/policies, xdr-api/aspm-cicd-and-application-security/policies, cortex-cloud-api/aspm-cicd-and-application-security/policies

APIs for managing policies

## List AppSec policies

[only XSIAM]

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for \`findingTypes\`, \`actions\`, or \`triggers\`, repeat the parameter (for example, \`triggers=pr\&triggers=cicd\`). Comma-separated values are not supported.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for \`findingTypes\`, \`actions\`, or \`triggers\`, repeat the parameter (for example, \`triggers=pr\&triggers=cicd\`). Comma-separated values are not supported.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Retrieves all Application Security policies, both out-of-the-box and custom. Use the query parameters to filter the list; filters are combined with a logical AND.\
> \
> To pass several values for \`findingTypes\`, \`actions\`, or \`triggers\`, repeat the parameter (for example, \`triggers=pr\&triggers=cicd\`). Comma-separated values are not supported.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/appsec/v1/policies` (GetPolicies)
Query parameters: `findingTypes` (array of `FindingType`): Type of security finding that the policy targets.; `actions` (array of `UnifiedAction`): Filter policies by action types; `status` (`PolicyStatus`): Filter policies by status; `triggers` (array of `Trigger`): Filter policies by trigger types; `isCustom` (boolean): Filter by custom policies (`true`) or system-provided policies (`false`)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK. An array of policies. The array is empty when no policy matches the filters.
  - (array of `PublicPolicy`)
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. A query parameter has an invalid value.
  - `ValidationErrorResponse`

Schemas:
- `FindingType` (string, enum: CICD_RISKS, VULNERABILITY, SECRETS, IAC_MISCONFIGURATION, CODE_WEAKNESS, LICENSES, OPERATIONAL_RISK, MALWARE, MALICIOUS_PACKAGE, DRIFT, ATTESTATION, IMAGE_MISCONFIGURATIONS, DAST): Type of security finding that a policy or an exception applies to. - `CICD_RISKS` — CI/CD pipeline misconfigurations and risks. - `VULNERABILITY` — Known vulnerabilities (CVEs) in software packages. - `SECRETS` — Hard-coded secrets such as keys and tokens. - `IAC_MISCONFIGURATION` — Misconfigurations in infrastructure-as-code templates. - `CODE_WEAKNESS` — Weaknesses in source code (SAST). - `LICENSES` — Open-source license violations. - `OPERATIONAL_RISK` — Operational risks of software packages, such as unmaintained or deprecated packages. - `MALWARE` — Malware detected in files or images. - `MALICIOUS_PACKAGE` — Packages identified as malicious. - `DRIFT` — Differences between infrastructure-as-code and the deployed cloud resources. - `ATTESTATION` — Software supply chain attestation findings. - `IMAGE_MISCONFIGURATIONS` — Misconfigurations in container images. - `DAST` — Findings from dynamic application security testing.
  - (string, enum: CICD_RISKS, VULNERABILITY, SECRETS, IAC_MISCONFIGURATION, CODE_WEAKNESS, LICENSES, OPERATIONAL_RISK, MALWARE, MALICIOUS_PACKAGE, DRIFT, ATTESTATION, IMAGE_MISCONFIGURATIONS, DAST): Type of security finding that a policy or an exception applies to. - `CICD_RISKS` — CI/CD pipeline misconfigurations and risks. - `VULNERABILITY` — Known vulnerabilities (CVEs) in software packages. - `SECRETS` — Hard-coded secrets such as keys and tokens. - `IAC_MISCONFIGURATION` — Misconfigurations in infrastructure-as-code templates. - `CODE_WEAKNESS` — Weaknesses in source code (SAST). - `LICENSES` — Open-source license violations. - `OPERATIONAL_RISK` — Operational risks of software packages, such as unmaintained or deprecated packages. - `MALWARE` — Malware detected in files or images. - `MALICIOUS_PACKAGE` — Packages identified as malicious. - `DRIFT` — Differences between infrastructure-as-code and the deployed cloud resources. - `ATTESTATION` — Software supply chain attestation findings. - `IMAGE_MISCONFIGURATIONS` — Misconfigurations in container images. - `DAST` — Findings from dynamic application security testing.
- `UnifiedAction` (string, enum: blockCiImage, blockCicd, blockPr, blockPreReceive, reportCicd, reportIde, reportIssue, reportPrComment, reportPreReceive): Action that a policy takes when it is triggered. - `blockCiImage` — Block a CI image. - `blockCicd` — Block a CI/CD pipeline. - `blockPr` — Block a pull request. - `blockPreReceive` — Block a push at the Git pre-receive hook. - `reportCicd` — Soft-fail a CI/CD pipeline or CI image. - `reportIde` — Show a report in the IDE. - `reportIssue` — Create an issue. - `reportPrComment` — Comment on a pull request. - `reportPreReceive` — Show a report at the Git pre-receive hook.
  - (string, enum: blockCiImage, blockCicd, blockPr, blockPreReceive, reportCicd, reportIde, reportIssue, reportPrComment, reportPreReceive): Action that a policy takes when it is triggered. - `blockCiImage` — Block a CI image. - `blockCicd` — Block a CI/CD pipeline. - `blockPr` — Block a pull request. - `blockPreReceive` — Block a push at the Git pre-receive hook. - `reportCicd` — Soft-fail a CI/CD pipeline or CI image. - `reportIde` — Show a report in the IDE. - `reportIssue` — Create an issue. - `reportPrComment` — Comment on a pull request. - `reportPreReceive` — Show a report at the Git pre-receive hook.
- `PolicyStatus` (string, default `enabled`, enum: disabled, enabled): Current status of the policy.
  - (string, default `enabled`, enum: disabled, enabled): Current status of the policy.
- `Trigger` (string, enum: periodic, cicd, pr, ciImage, imageRegistry, ide, preReceive): Scan stage at which a policy is evaluated. - `periodic` — Periodic repository scans. - `cicd` — CI/CD pipeline scans. - `pr` — Pull request scans. - `ciImage` — CI image scans. - `imageRegistry` — Image registry scans. - `ide` — Scans in the developer's IDE. - `preReceive` — Git pre-receive hook checks on pushes.
  - (string, enum: periodic, cicd, pr, ciImage, imageRegistry, ide, preReceive): Scan stage at which a policy is evaluated. - `periodic` — Periodic repository scans. - `cicd` — CI/CD pipeline scans. - `pr` — Pull request scans. - `ciImage` — CI image scans. - `imageRegistry` — Image registry scans. - `ide` — Scans in the developer's IDE. - `preReceive` — Git pre-receive hook checks on pushes.
- `PublicPolicy` (object): A policy as returned by the API.
  - A policy as returned by the API.
  - `assetGroupIds` (array of number double): IDs of the asset groups the policy applies to. When empty, the policy applies to all asset groups.
  - `conditions` (required): Conditions that select the findings the policy applies to. Every clause must include a `Finding Type` field.
    - allOf:
      - `CortexCondition`
    - (): Conditions that select the findings the policy applies to. Every clause must include a `Finding Type` field.
  - `createdBy` (string, required): User or API key that created the policy.
  - `dateCreated` (string): Date and time the policy was created.
  - `dateDeleted` (string): The date and time when the policy was deleted
  - `dateModified` (string): Date and time the policy was last modified.
  - `deletedBy` (string): User or API key that deleted the policy.
  - `description` (string): Description of the policy.
  - `exceptionIds` (array of string, required): IDs of the policy exceptions bound to this policy.
  - `id` (string, required): Unique identifier (UUID) of the policy.
  - `isClonable` (boolean): Whether the policy can be cloned in the console.
  - `isCustom` (boolean, required): `true` for a custom policy; `false` for an out-of-the-box policy. Only custom policies can be updated or deleted.
  - `isEditable` (boolean): Whether the policy can be edited in the console.
  - `lastTriggered` (string): Date and time the policy was last triggered.
  - `modifiedBy` (string): User or API key that last modified the policy.
  - `name` (string, required): Name of the policy. It must be unique.
  - `onlyApplyToAiScanner` (boolean): When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
  - `overrideIssueSeverity` (): Severity assigned to issues created by this policy, replacing the finding severity.
    - allOf:
      - `PolicyOverrideIssueSeverity`
    - (): Severity assigned to issues created by this policy, replacing the finding severity.
  - `policyType` (string): Category of the policy, such as `code_image_scanners` or `cicd_configuration_scanners`.
  - `relatedDetectionRules` (array of string, required): Detection rules related to the policy. Derived from `conditions`; you normally do not set it.
  - `scope` (required): Scope that selects the assets the policy applies to, such as repositories, applications and asset groups.
    - allOf:
      - `CortexCondition`
    - (): Scope that selects the assets the policy applies to, such as repositories, applications and asset groups.
  - `scopeFields` (): The scope fields that can be used in the policy scope.
    - allOf:
      - `ScopeFieldsDefinition`
    - (): The scope fields that can be used in the policy scope.
  - `status` (required): Whether the policy is enabled or disabled.
    - allOf:
      - `PolicyStatus`
    - (): Whether the policy is enabled or disabled.
  - `suggestionHash` (string): Identifier of the policy suggestion this policy was created from.
  - `suggestionId` (string): ID of the policy suggestion this policy was created from.
  - `triggers` (required): The scan stages at which the policy is evaluated, and the actions taken at each stage.
    - allOf:
      - `AppsecPolicyTriggersandActions`
    - (): The scan stages at which the policy is evaluated, and the actions taken at each stage.
  - `version` (number double, required): Version of the policy. It increases by one with each update.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `ApplicationsScopeField` (string, enum: application_business_criticality, application_business_owner, application_business_unit): Scope field that selects assets by application attributes. - `application_business_criticality` — Business criticality of the application. - `application_business_owner` — Business owner of the application. - `application_business_unit` — Business unit of the application.
  - (string, enum: application_business_criticality, application_business_owner, application_business_unit): Scope field that selects assets by application attributes. - `application_business_criticality` — Business criticality of the application. - `application_business_owner` — Business owner of the application. - `application_business_unit` — Business unit of the application.
- `AppsecPolicyTriggersandActions` (object): Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - `ciImage` (object, required): Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI image.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI image in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `cicd` (object, required, minProperties 1, maxProperties 3): Configuration for the CI Code trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI/CD pipeline.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Code Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `ide` (object, required): Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
    - `actions` (object, required): Actions to take when the policy is triggered in the IDE. All actions are required.
      - `reportIde` (boolean, required): Indicates if triggering the policy should show an informative report in the IDE.
    - `isEnabled` (boolean, required): Indicates whether the IDE Scan trigger is enabled.
  - `imageRegistry` (object, required): Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required): Indicates whether the Registry Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `periodic` (object, required, minProperties 1, maxProperties 3): Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
    - `actions` (object, required, minProperties 1, maxProperties 2): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the Periodic Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `pr` (object, required, minProperties 1, maxProperties 3): Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPr` (boolean, required): Indicates if triggering the policy should block the pull request.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
      - `reportPrComment` (boolean, required): Indicates if triggering the policy should create comments on the pull request.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the PR Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `preReceive` (object, required): Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPreReceive` (boolean, required): Indicates if triggering the policy should block the push at the Git pre-receive hook.
      - `reportPreReceive` (boolean, required): Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the pre-receive trigger is enabled.
- `CICDOnlyScopeField` (string, enum: cicd_instance_id, cicd_instance_name, cicd_pipeline_id, cicd_pipeline_name, collaborator_email, collaborator_inactive_days, collaborator_mfa_enabled, collaborator_name, repository_organization, repository_organization_name): Scope field that applies only to CI/CD related assets. - `cicd_instance_id` — ID of the CI/CD instance. - `cicd_instance_name` — Name of the CI/CD instance. - `cicd_pipeline_id` — ID of the CI/CD pipeline. - `cicd_pipeline_name` — Name of the CI/CD pipeline. - `collaborator_email` — Email address of the collaborator. - `collaborator_inactive_days` — Number of days the collaborator has been inactive. - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled. - `collaborator_name` — Name of the collaborator. - `repository_organization` — ID of the repository organization. - `repository_organization_name` — Name of the repository organization.
  - (string, enum: cicd_instance_id, cicd_instance_name, cicd_pipeline_id, cicd_pipeline_name, collaborator_email, collaborator_inactive_days, collaborator_mfa_enabled, collaborator_name, repository_organization, repository_organization_name): Scope field that applies only to CI/CD related assets. - `cicd_instance_id` — ID of the CI/CD instance. - `cicd_instance_name` — Name of the CI/CD instance. - `cicd_pipeline_id` — ID of the CI/CD pipeline. - `cicd_pipeline_name` — Name of the CI/CD pipeline. - `collaborator_email` — Email address of the collaborator. - `collaborator_inactive_days` — Number of days the collaborator has been inactive. - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled. - `collaborator_name` — Name of the collaborator. - `repository_organization` — ID of the repository organization. - `repository_organization_name` — Name of the repository organization.
- `CodeOnlyScopeField` (string, enum: has_access_sensitive_data, has_deployed_assets, has_internet_exposed, has_leverage_privileged_capabilities, image_names, repository_labels, source_branch): Scope field that applies only to code repository assets. - `has_access_sensitive_data` — Whether the repository has access to sensitive data. - `has_deployed_assets` — Whether the repository has deployed assets. - `has_internet_exposed` — Whether the repository is internet exposed. - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities. - `image_names` — Names of the images built from the repository. - `repository_labels` — Labels assigned to the repository. - `source_branch` — Source branch of the scan.
  - (string, enum: has_access_sensitive_data, has_deployed_assets, has_internet_exposed, has_leverage_privileged_capabilities, image_names, repository_labels, source_branch): Scope field that applies only to code repository assets. - `has_access_sensitive_data` — Whether the repository has access to sensitive data. - `has_deployed_assets` — Whether the repository has deployed assets. - `has_internet_exposed` — Whether the repository is internet exposed. - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities. - `image_names` — Names of the images built from the repository. - `repository_labels` — Labels assigned to the repository. - `source_branch` — Source branch of the scan.
- `CommonScopeField` (string, enum: asset_tags, asset_type_id, business_application_names, category, is_public_repository, repository_id, repository_name, repository_provider, xdm__asset__tags): Scope field that applies to both code and CI/CD assets. - `asset_tags` — Tags assigned to the asset. - `asset_type_id` — Type of the asset. - `business_application_names` — Names of the business applications the asset belongs to. - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`. - `is_public_repository` — Whether the repository is public. - `repository_id` — ID of the repository. - `repository_name` — Name of the repository. - `repository_provider` — Git provider of the repository. - `xdm__asset__tags` — Asset tags in the Cortex data model.
  - (string, enum: asset_tags, asset_type_id, business_application_names, category, is_public_repository, repository_id, repository_name, repository_provider, xdm__asset__tags): Scope field that applies to both code and CI/CD assets. - `asset_tags` — Tags assigned to the asset. - `asset_type_id` — Type of the asset. - `business_application_names` — Names of the business applications the asset belongs to. - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`. - `is_public_repository` — Whether the repository is public. - `repository_id` — ID of the repository. - `repository_name` — Name of the repository. - `repository_provider` — Git provider of the repository. - `xdm__asset__tags` — Asset tags in the Cortex data model.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `DefaultScopeField` (string, enum: xdm__asset__id, xdm__asset__name): Scope field that is available by default on every finding. - `xdm__asset__id` — ID of the asset in the Cortex data model. - `xdm__asset__name` — Name of the asset in the Cortex data model.
  - (string, enum: xdm__asset__id, xdm__asset__name): Scope field that is available by default on every finding. - `xdm__asset__id` — ID of the asset in the Cortex data model. - `xdm__asset__name` — Name of the asset in the Cortex data model.
- `DriftOnlyScopeField` (string, enum: cloud_account, cloud_region): Scope field that applies only to infrastructure-as-code drift findings. - `cloud_account` — Cloud account of the drifted resource. - `cloud_region` — Cloud region of the drifted resource.
  - (string, enum: cloud_account, cloud_region): Scope field that applies only to infrastructure-as-code drift findings. - `cloud_account` — Cloud account of the drifted resource. - `cloud_region` — Cloud region of the drifted resource.
- `PolicyOverrideIssueSeverity` (string, enum: Critical, High, Low, Medium): Severity to assign to issues that a policy creates. - `Critical` — Critical severity. - `High` — High severity. - `Low` — Low severity. - `Medium` — Medium severity.
  - (string, enum: Critical, High, Low, Medium): Severity to assign to issues that a policy creates. - `Critical` — Critical severity. - `High` — High severity. - `Low` — Low severity. - `Medium` — Medium severity.
- `ScopeFieldsDefinition` (object): The scope fields that you can use in a policy `scope`, grouped by the context they apply to.
  - The scope fields that you can use in a policy `scope`, grouped by the context they apply to.
  - `applicationsScopeFields` (array of `ApplicationsScopeField`, required): Fields that select assets by application attributes.
  - `cicdOnlyScopeFields` (array of `CICDOnlyScopeField`, required): Fields that apply only to CI/CD related assets.
  - `codeOnlyScopeFields` (array of `CodeOnlyScopeField`, required): Fields that apply only to code repository assets.
  - `commonScopeFields` (array of `CommonScopeField`, required): Fields that apply to both code and CI/CD assets.
  - `defaultScopeFields` (array of `DefaultScopeField`, required): Fields that are available by default on every finding.
  - `driftOnlyScopeFields` (array of `DriftOnlyScopeField`, required): Fields that apply only to infrastructure-as-code drift findings.

## Create an AppSec policy

[only XSIAM]

> Creates a new Application Security policy.\
> \
> An application security policy defines how a system responds to application security threats. Each policy consists of \*\*Conditions\*\*, \*\*Scope\*\*, \*\*Triggers\*\*, and \*\*Actions\*\*. \
> \
> \*\*Triggers\*\* determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while \*\*Actions\*\* are executed only when both the \*\*Condition\*\* and \*\*Scope\*\* criteria are met. \
> \
> \*\*Actions\*\* can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. \
> \
> \> \*\*Note:\*\* To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role\*\*: Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to \*\*Edit\*\*.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.\
> \
> \#### Limitations\
> \
> Be aware of the following limitations when creating policies:\
> \
> \##### Trigger and Action Constraints by Finding Type\
> \
> 1\. \*\*Code & Image scanners Finding Types\*\* (for example, \`IAC\_MISCONFIGURATION\`, \`SECRETS\`, \`VULNERABILITY\`, \`LICENSES\`, \`OPERATIONAL\_RISK\`, \`CODE\_WEAKNESS\`, \`MALWARE\`, \`MALICIOUS\_PACKAGE\`, \`IMAGE\_MISCONFIGURATIONS\`, and \`DAST\` (Dynamic Application Testing))\
> \
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Asset Type\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Tags\
>      \* Image Names\
>      \* Source Branch\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
>      \* Repository labels\
>      \* Image Architecture\
>      \* Organization URL\
>    \* The \`category\` parameter only supports \`Application\`, \`Container Image\` and \`Repository\` values.     \
>    \* Setting the \`overrideIssueSeverity\` parameter is mandatory when \`ciImage\` or \`imageRegistry\` actions are enabled.\
> \
> 2\. \*\*CI/CD Risks Finding Type\*\* (\`CICD\_RISKS\` and \`ATTESTATION\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter supports only the following values:\
>      \* Category\
>      \* Application\
>      \* Azure Repos User\
>      \* Bitbucket DataCenter User\
>      \* Bitbucket User\
>      \* GitHub Enterprise User\
>      \* GitHub User\
>      \* GitLab Self-Managed User\
>      \* GitLab User\
>      \* CI/CD Instance\
>      \* CI/CD Pipeline\
>      \* VCS Organization\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Asset Type\
>      \* Provider\
>      \* Tags\
>      \* Business Application Names\
>      \* Asset Id\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* CI/CD Instance Name\
>      \* CI/CD Instance Id\
>      \* CI/CD Pipeline Name\
>      \* CI/CD Pipeline Id\
>      \* VCS Collaborator Name\
>      \* VCS Collaborator Email\
>      \* VCS Collaborator MFA Enabled\
>      \* VCS Collaborator Last Observed\
>      \* VCS Organization Name\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>    \
> 3\. \*\*Drift Finding Type\*\* (\`DRIFT\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter only supports \`Application\` and \`Repository\` values.\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Cloud Account\
>      \* Cloud Region\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
> \
> \##### General Policy Constraints\
> 1\. \*\*Third-Party Integration Data\*\*\
> \
>    \* For ingested data from third-party integrations:\
> \
>      \* Only the \*\*periodic\*\* scan trigger is supported, along with the \`ingestedData\` action that must be explicitly configured.\
> \
> \
> 2\. \*\*Multiple Finding Types in Conditions\*\*\
> \
>    \* When selecting multiple \`Finding Type\` values within a single condition, only common filters across those types are available.\
>    \* To use filters specific to a \`Finding Type\`, add another condition group that is separated by the \*\*OR\*\* operator.\
> \
> 3\. \*\*Condition and Scope Depth\*\*\
> \
>    \* The UI supports up to \*\*2 levels\*\* of depth for conditions and scope.\
>    \* The API allows up to \*\*10 levels\*\* of depth for more complex policy configurations.\
> \
> 4\. \*\*Scope vs. Asset Groups\*\*\
> \
>    \* You must define either a \*\*scope\*\* (detailed asset filters) or specify \*\*assetGroupIds\*\*, but \*\*not\*\* both in the same policy.\
>    \* If both fields are defined (contain values), then only the \*\*assetGroupIds\*\* will be applied and the \*\*scope\*\* will be ignored.\
> \
> 5\. \*\*Empty Results during Configuration\*\*\
> \
>    \* \`Conditions\` and \`scope\` filters may return \*\*empty results\*\* during policy configuration.\
>    \* Policies can still be saved for future use. \
>    \* Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.

[/only]

[only XDR]

> Creates a new Application Security policy.\
> \
> An application security policy defines how a system responds to application security threats. Each policy consists of \*\*Conditions\*\*, \*\*Scope\*\*, \*\*Triggers\*\*, and \*\*Actions\*\*. \
> \
> \*\*Triggers\*\* determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while \*\*Actions\*\* are executed only when both the \*\*Condition\*\* and \*\*Scope\*\* criteria are met. \
> \
> \*\*Actions\*\* can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. \
> \
> \> \*\*Note:\*\* To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role\*\*: Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to \*\*Edit\*\*.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.\
> \
> \#### Limitations\
> \
> Be aware of the following limitations when creating policies:\
> \
> \##### Trigger and Action Constraints by Finding Type\
> \
> 1\. \*\*Code & Image scanners Finding Types\*\* (for example, \`IAC\_MISCONFIGURATION\`, \`SECRETS\`, \`VULNERABILITY\`, \`LICENSES\`, \`OPERATIONAL\_RISK\`, \`CODE\_WEAKNESS\`, \`MALWARE\`, \`MALICIOUS\_PACKAGE\`, \`IMAGE\_MISCONFIGURATIONS\`, and \`DAST\` (Dynamic Application Testing))\
> \
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Asset Type\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Tags\
>      \* Image Names\
>      \* Source Branch\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
>      \* Repository labels\
>      \* Image Architecture\
>      \* Organization URL\
>    \* The \`category\` parameter only supports \`Application\`, \`Container Image\` and \`Repository\` values.     \
>    \* Setting the \`overrideIssueSeverity\` parameter is mandatory when \`ciImage\` or \`imageRegistry\` actions are enabled.\
> \
> 2\. \*\*CI/CD Risks Finding Type\*\* (\`CICD\_RISKS\` and \`ATTESTATION\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter supports only the following values:\
>      \* Category\
>      \* Application\
>      \* Azure Repos User\
>      \* Bitbucket DataCenter User\
>      \* Bitbucket User\
>      \* GitHub Enterprise User\
>      \* GitHub User\
>      \* GitLab Self-Managed User\
>      \* GitLab User\
>      \* CI/CD Instance\
>      \* CI/CD Pipeline\
>      \* VCS Organization\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Asset Type\
>      \* Provider\
>      \* Tags\
>      \* Business Application Names\
>      \* Asset Id\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* CI/CD Instance Name\
>      \* CI/CD Instance Id\
>      \* CI/CD Pipeline Name\
>      \* CI/CD Pipeline Id\
>      \* VCS Collaborator Name\
>      \* VCS Collaborator Email\
>      \* VCS Collaborator MFA Enabled\
>      \* VCS Collaborator Last Observed\
>      \* VCS Organization Name\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>    \
> 3\. \*\*Drift Finding Type\*\* (\`DRIFT\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter only supports \`Application\` and \`Repository\` values.\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Cloud Account\
>      \* Cloud Region\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
> \
> \##### General Policy Constraints\
> 1\. \*\*Third-Party Integration Data\*\*\
> \
>    \* For ingested data from third-party integrations:\
> \
>      \* Only the \*\*periodic\*\* scan trigger is supported, along with the \`ingestedData\` action that must be explicitly configured.\
> \
> \
> 2\. \*\*Multiple Finding Types in Conditions\*\*\
> \
>    \* When selecting multiple \`Finding Type\` values within a single condition, only common filters across those types are available.\
>    \* To use filters specific to a \`Finding Type\`, add another condition group that is separated by the \*\*OR\*\* operator.\
> \
> 3\. \*\*Condition and Scope Depth\*\*\
> \
>    \* The UI supports up to \*\*2 levels\*\* of depth for conditions and scope.\
>    \* The API allows up to \*\*10 levels\*\* of depth for more complex policy configurations.\
> \
> 4\. \*\*Scope vs. Asset Groups\*\*\
> \
>    \* You must define either a \*\*scope\*\* (detailed asset filters) or specify \*\*assetGroupIds\*\*, but \*\*not\*\* both in the same policy.\
>    \* If both fields are defined (contain values), then only the \*\*assetGroupIds\*\* will be applied and the \*\*scope\*\* will be ignored.\
> \
> 5\. \*\*Empty Results during Configuration\*\*\
> \
>    \* \`Conditions\` and \`scope\` filters may return \*\*empty results\*\* during policy configuration.\
>    \* Policies can still be saved for future use. \
>    \* Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.

[/only]

[only CLOUD]

> Creates a new Application Security policy.\
> \
> An application security policy defines how a system responds to application security threats. Each policy consists of \*\*Conditions\*\*, \*\*Scope\*\*, \*\*Triggers\*\*, and \*\*Actions\*\*. \
> \
> \*\*Triggers\*\* determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while \*\*Actions\*\* are executed only when both the \*\*Condition\*\* and \*\*Scope\*\* criteria are met. \
> \
> \*\*Actions\*\* can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. \
> \
> \> \*\*Note:\*\* To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role\*\*: Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to \*\*Edit\*\*.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.\
> \
> \#### Limitations\
> \
> Be aware of the following limitations when creating policies:\
> \
> \##### Trigger and Action Constraints by Finding Type\
> \
> 1\. \*\*Code & Image scanners Finding Types\*\* (for example, \`IAC\_MISCONFIGURATION\`, \`SECRETS\`, \`VULNERABILITY\`, \`LICENSES\`, \`OPERATIONAL\_RISK\`, \`CODE\_WEAKNESS\`, \`MALWARE\`, \`MALICIOUS\_PACKAGE\`, \`IMAGE\_MISCONFIGURATIONS\`, and \`DAST\` (Dynamic Application Testing))\
> \
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Asset Type\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Tags\
>      \* Image Names\
>      \* Source Branch\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
>      \* Repository labels\
>      \* Image Architecture\
>      \* Organization URL\
>    \* The \`category\` parameter only supports \`Application\`, \`Container Image\` and \`Repository\` values.     \
>    \* Setting the \`overrideIssueSeverity\` parameter is mandatory when \`ciImage\` or \`imageRegistry\` actions are enabled.\
> \
> 2\. \*\*CI/CD Risks Finding Type\*\* (\`CICD\_RISKS\` and \`ATTESTATION\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter supports only the following values:\
>      \* Category\
>      \* Application\
>      \* Azure Repos User\
>      \* Bitbucket DataCenter User\
>      \* Bitbucket User\
>      \* GitHub Enterprise User\
>      \* GitHub User\
>      \* GitLab Self-Managed User\
>      \* GitLab User\
>      \* CI/CD Instance\
>      \* CI/CD Pipeline\
>      \* VCS Organization\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Asset Type\
>      \* Provider\
>      \* Tags\
>      \* Business Application Names\
>      \* Asset Id\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* CI/CD Instance Name\
>      \* CI/CD Instance Id\
>      \* CI/CD Pipeline Name\
>      \* CI/CD Pipeline Id\
>      \* VCS Collaborator Name\
>      \* VCS Collaborator Email\
>      \* VCS Collaborator MFA Enabled\
>      \* VCS Collaborator Last Observed\
>      \* VCS Organization Name\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>    \
> 3\. \*\*Drift Finding Type\*\* (\`DRIFT\`)\
> \
>    \* Only the Code \*\*Periodic Scan\*\* trigger is supported.\
>    \* Only the \*\*reportIssue\*\* action is available.\
>    \* For \*\*conditions\*\*, the \`category\` parameter only supports \`Application\` and \`Repository\` values.\
>    \* For \*\*scope filters\*\*, only the following parameters are supported:\
>      \* Category\
>      \* Provider\
>      \* Business Application Names\
>      \* Application Business Criticality\
>      \* Application Business Owner\
>      \* Application Business Unit\
>      \* Asset Id\
>      \* Cloud Account\
>      \* Cloud Region\
>      \* Repository Name\
>      \* Repository Id\
>      \* Is Public Repository\
>      \* Has Deployed Assets\
>      \* Has Internet-exposed deployed assets\
>      \* Has deployed assets with Access to sensitive data\
>      \* Has deployed assets with privileged capabilities\
> \
> \##### General Policy Constraints\
> 1\. \*\*Third-Party Integration Data\*\*\
> \
>    \* For ingested data from third-party integrations:\
> \
>      \* Only the \*\*periodic\*\* scan trigger is supported, along with the \`ingestedData\` action that must be explicitly configured.\
> \
> \
> 2\. \*\*Multiple Finding Types in Conditions\*\*\
> \
>    \* When selecting multiple \`Finding Type\` values within a single condition, only common filters across those types are available.\
>    \* To use filters specific to a \`Finding Type\`, add another condition group that is separated by the \*\*OR\*\* operator.\
> \
> 3\. \*\*Condition and Scope Depth\*\*\
> \
>    \* The UI supports up to \*\*2 levels\*\* of depth for conditions and scope.\
>    \* The API allows up to \*\*10 levels\*\* of depth for more complex policy configurations.\
> \
> 4\. \*\*Scope vs. Asset Groups\*\*\
> \
>    \* You must define either a \*\*scope\*\* (detailed asset filters) or specify \*\*assetGroupIds\*\*, but \*\*not\*\* both in the same policy.\
>    \* If both fields are defined (contain values), then only the \*\*assetGroupIds\*\* will be applied and the \*\*scope\*\* will be ignored.\
> \
> 5\. \*\*Empty Results during Configuration\*\*\
> \
>    \* \`Conditions\` and \`scope\` filters may return \*\*empty results\*\* during policy configuration.\
>    \* Policies can still be saved for future use. \
>    \* Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

[only XSIAM]

**POST** `/public_api/appsec/v1/policies` (CreatePolicy)
Creates a new Application Security policy. An application security policy defines how a system responds to application security threats. Each policy consists of **Conditions**, **Scope**, **Triggers**, and **Actions**. **Triggers** determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while **Actions** are executed only when both the **Condition** and **Scope** criteria are met. **Actions** can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. > **Note:** To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline. For the fields you can use in `conditions` and `scope`, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables. **Required role**: Any role with AppSec Policies (`app_sec_policies_edit`) set to **Edit**. **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only. #### Limitations Be aware of the following limitations when creating policies: ##### Trigger and Action Constraints by Finding Type 1. **Code & Image scanners Finding Types** (for example, `IAC_MISCONFIGURATION`, `SECRETS`, `VULNERABILITY`, `LICENSES`, `OPERATIONAL_RISK`, `CODE_WEAKNESS`, `MALWARE`, `MALICIOUS_PACKAGE`, `IMAGE_MISCONFIGURATIONS`, and `DAST` (Dynamic Application Testing)) * For **scope filters**, only the following parameters are supported: * Asset Type * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Tags * Image Names * Source Branch * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities * Repository labels * Image Architecture * Organization URL * The `category` parameter only supports `Application`, `Container Image` and `Repository` values. * Setting the `overrideIssueSeverity` parameter is mandatory when `ciImage` or `imageRegistry` actions are enabled. 2. **CI/CD Risks Finding Type** (`CICD_RISKS` and `ATTESTATION`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter supports only the following values: * Category * Application * Azure Repos User * Bitbucket DataCenter User * Bitbucket User * GitHub Enterprise User * GitHub User * GitLab Self-Managed User * GitLab User * CI/CD Instance * CI/CD Pipeline * VCS Organization * For **scope filters**, only the following parameters are supported: * Category * Asset Type * Provider * Tags * Business Application Names * Asset Id * Application Business Criticality * Application Business Owner * CI/CD Instance Name * CI/CD Instance Id * CI/CD Pipeline Name * CI/CD Pipeline Id * VCS Collaborator Name * VCS Collaborator Email * VCS Collaborator MFA Enabled * VCS Collaborator Last Observed * VCS Organization Name * Repository Name * Repository Id * Is Public Repository 3. **Drift Finding Type** (`DRIFT`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter only supports `Application` and `Repository` values. * For **scope filters**, only the following parameters are supported: * Category * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Cloud Account * Cloud Region * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities ##### General Policy Constraints 1. **Third-Party Integration Data** * For ingested data from third-party integrations: * Only the **periodic** scan trigger is supported, along with the `ingestedData` action that must be explicitly configured. 2. **Multiple Finding Types in Conditions** * When selecting multiple `Finding Type` values within a single condition, only common filters across those types are available. * To use filters specific to a `Finding Type`, add another condition group that is separated by the **OR** operator. 3. **Condition and Scope Depth** * The UI supports up to **2 levels** of depth for conditions and scope. * The API allows up to **10 levels** of depth for more complex policy configurations. 4. **Scope vs. Asset Groups** * You must define either a **scope** (detailed asset filters) or specify **assetGroupIds**, but **not** both in the same policy. * If both fields are defined (contain values), then only the **assetGroupIds** will be applied and the **scope** will be ignored. 5. **Empty Results during Configuration** * `Conditions` and `scope` filters may return **empty results** during policy configuration. * Policies can still be saved for future use. * Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateRequest`
Responses:
- 204: No Content. The policy was created. The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. The request body failed validation or breaks a policy rule (for example, a duplicate name or no enabled trigger). If `exceptionIds` contains an ID that cannot be linked, the response lists the reason for each ID: `rejected`: the exception isn't approved yet (it's pending approval) or it was rejected.
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

[/only]

[only XDR]

**POST** `/public_api/appsec/v1/policies` (CreatePolicy)
Creates a new Application Security policy. An application security policy defines how a system responds to application security threats. Each policy consists of **Conditions**, **Scope**, **Triggers**, and **Actions**. **Triggers** determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while **Actions** are executed only when both the **Condition** and **Scope** criteria are met. **Actions** can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. > **Note:** To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline. For the fields you can use in `conditions` and `scope`, see the [Supported Condition Fields](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and [Supported Scope Fields](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables. **Required role**: Any role with AppSec Policies (`app_sec_policies_edit`) set to **Edit**. **Required license:** Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB. #### Limitations Be aware of the following limitations when creating policies: ##### Trigger and Action Constraints by Finding Type 1. **Code & Image scanners Finding Types** (for example, `IAC_MISCONFIGURATION`, `SECRETS`, `VULNERABILITY`, `LICENSES`, `OPERATIONAL_RISK`, `CODE_WEAKNESS`, `MALWARE`, `MALICIOUS_PACKAGE`, `IMAGE_MISCONFIGURATIONS`, and `DAST` (Dynamic Application Testing)) * For **scope filters**, only the following parameters are supported: * Asset Type * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Tags * Image Names * Source Branch * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities * Repository labels * Image Architecture * Organization URL * The `category` parameter only supports `Application`, `Container Image` and `Repository` values. * Setting the `overrideIssueSeverity` parameter is mandatory when `ciImage` or `imageRegistry` actions are enabled. 2. **CI/CD Risks Finding Type** (`CICD_RISKS` and `ATTESTATION`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter supports only the following values: * Category * Application * Azure Repos User * Bitbucket DataCenter User * Bitbucket User * GitHub Enterprise User * GitHub User * GitLab Self-Managed User * GitLab User * CI/CD Instance * CI/CD Pipeline * VCS Organization * For **scope filters**, only the following parameters are supported: * Category * Asset Type * Provider * Tags * Business Application Names * Asset Id * Application Business Criticality * Application Business Owner * CI/CD Instance Name * CI/CD Instance Id * CI/CD Pipeline Name * CI/CD Pipeline Id * VCS Collaborator Name * VCS Collaborator Email * VCS Collaborator MFA Enabled * VCS Collaborator Last Observed * VCS Organization Name * Repository Name * Repository Id * Is Public Repository 3. **Drift Finding Type** (`DRIFT`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter only supports `Application` and `Repository` values. * For **scope filters**, only the following parameters are supported: * Category * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Cloud Account * Cloud Region * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities ##### General Policy Constraints 1. **Third-Party Integration Data** * For ingested data from third-party integrations: * Only the **periodic** scan trigger is supported, along with the `ingestedData` action that must be explicitly configured. 2. **Multiple Finding Types in Conditions** * When selecting multiple `Finding Type` values within a single condition, only common filters across those types are available. * To use filters specific to a `Finding Type`, add another condition group that is separated by the **OR** operator. 3. **Condition and Scope Depth** * The UI supports up to **2 levels** of depth for conditions and scope. * The API allows up to **10 levels** of depth for more complex policy configurations. 4. **Scope vs. Asset Groups** * You must define either a **scope** (detailed asset filters) or specify **assetGroupIds**, but **not** both in the same policy. * If both fields are defined (contain values), then only the **assetGroupIds** will be applied and the **scope** will be ignored. 5. **Empty Results during Configuration** * `Conditions` and `scope` filters may return **empty results** during policy configuration. * Policies can still be saved for future use. * Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateRequest`
Responses:
- 204: No Content. The policy was created. The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. The request body failed validation or breaks a policy rule (for example, a duplicate name or no enabled trigger). If `exceptionIds` contains an ID that cannot be linked, the response lists the reason for each ID: `rejected`: the exception isn't approved yet (it's pending approval) or it was rejected.
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

[/only]

[only CLOUD]

**POST** `/public_api/appsec/v1/policies` (CreatePolicy)
Creates a new Application Security policy. An application security policy defines how a system responds to application security threats. Each policy consists of **Conditions**, **Scope**, **Triggers**, and **Actions**. **Triggers** determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while **Actions** are executed only when both the **Condition** and **Scope** criteria are met. **Actions** can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. > **Note:** To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline. For the fields you can use in `conditions` and `scope`, see the [Supported Condition Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and [Supported Scope Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables. **Required role**: Any role with AppSec Policies (`app_sec_policies_edit`) set to **Edit**. **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on. #### Limitations Be aware of the following limitations when creating policies: ##### Trigger and Action Constraints by Finding Type 1. **Code & Image scanners Finding Types** (for example, `IAC_MISCONFIGURATION`, `SECRETS`, `VULNERABILITY`, `LICENSES`, `OPERATIONAL_RISK`, `CODE_WEAKNESS`, `MALWARE`, `MALICIOUS_PACKAGE`, `IMAGE_MISCONFIGURATIONS`, and `DAST` (Dynamic Application Testing)) * For **scope filters**, only the following parameters are supported: * Asset Type * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Tags * Image Names * Source Branch * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities * Repository labels * Image Architecture * Organization URL * The `category` parameter only supports `Application`, `Container Image` and `Repository` values. * Setting the `overrideIssueSeverity` parameter is mandatory when `ciImage` or `imageRegistry` actions are enabled. 2. **CI/CD Risks Finding Type** (`CICD_RISKS` and `ATTESTATION`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter supports only the following values: * Category * Application * Azure Repos User * Bitbucket DataCenter User * Bitbucket User * GitHub Enterprise User * GitHub User * GitLab Self-Managed User * GitLab User * CI/CD Instance * CI/CD Pipeline * VCS Organization * For **scope filters**, only the following parameters are supported: * Category * Asset Type * Provider * Tags * Business Application Names * Asset Id * Application Business Criticality * Application Business Owner * CI/CD Instance Name * CI/CD Instance Id * CI/CD Pipeline Name * CI/CD Pipeline Id * VCS Collaborator Name * VCS Collaborator Email * VCS Collaborator MFA Enabled * VCS Collaborator Last Observed * VCS Organization Name * Repository Name * Repository Id * Is Public Repository 3. **Drift Finding Type** (`DRIFT`) * Only the Code **Periodic Scan** trigger is supported. * Only the **reportIssue** action is available. * For **conditions**, the `category` parameter only supports `Application` and `Repository` values. * For **scope filters**, only the following parameters are supported: * Category * Provider * Business Application Names * Application Business Criticality * Application Business Owner * Application Business Unit * Asset Id * Cloud Account * Cloud Region * Repository Name * Repository Id * Is Public Repository * Has Deployed Assets * Has Internet-exposed deployed assets * Has deployed assets with Access to sensitive data * Has deployed assets with privileged capabilities ##### General Policy Constraints 1. **Third-Party Integration Data** * For ingested data from third-party integrations: * Only the **periodic** scan trigger is supported, along with the `ingestedData` action that must be explicitly configured. 2. **Multiple Finding Types in Conditions** * When selecting multiple `Finding Type` values within a single condition, only common filters across those types are available. * To use filters specific to a `Finding Type`, add another condition group that is separated by the **OR** operator. 3. **Condition and Scope Depth** * The UI supports up to **2 levels** of depth for conditions and scope. * The API allows up to **10 levels** of depth for more complex policy configurations. 4. **Scope vs. Asset Groups** * You must define either a **scope** (detailed asset filters) or specify **assetGroupIds**, but **not** both in the same policy. * If both fields are defined (contain values), then only the **assetGroupIds** will be applied and the **scope** will be ignored. 5. **Empty Results during Configuration** * `Conditions` and `scope` filters may return **empty results** during policy configuration. * Policies can still be saved for future use. * Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateRequest`
Responses:
- 204: No Content. The policy was created. The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. The request body failed validation or breaks a policy rule (for example, a duplicate name or no enabled trigger). If `exceptionIds` contains an ID that cannot be linked, the response lists the reason for each ID: `rejected`: the exception isn't approved yet (it's pending approval) or it was rejected.
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

[/only]

Schemas:
- `CreateRequest` (object): Define the Application Security policy. **Notes:** - The `policyType` field is auto-assigned by the API based on the `Finding Type` in conditions, it is not set in the request body. - The `conditions` and `scope` fields are required. The `scope` can be set to `{}` for global scope."
  - Define the Application Security policy. **Notes:** - The `policyType` field is auto-assigned by the API based on the `Finding Type` in conditions, it is not set in the request body. - The `conditions` and `scope` fields are required. The `scope` can be set to `{}` for global scope."
  - `assetGroupIds` (array of number double): A list of asset group IDs that the policy should apply to. If the list is empty, the policy applies globally, unless other scope conditions are defined. **Note** : Cannot be used with the `scope` parameter.
  - `conditions` (`PolicyCondition`, required)
  - `description` (string): A brief description of the AppSec policy's purpose.
  - `enabled` (boolean): Whether the policy is enabled upon creation.
  - `exceptionIds` (array of string): IDs of the policy exceptions bound to this policy. Omit to leave the bindings unchanged, send an empty array to remove all bindings, or send a list to replace the current bindings. Requires the policy exception edit permission. Only `APPROVED`, non-expired exceptions bound in `SPECIFIC` mode can be linked. Any other ID returns `422`, with the reason for each ID: `notFound`, `rejected` (the exception isn't approved yet (it's pending approval) or it was rejected), `expired` or `globalMode`.
  - `name` (string, required): A unique name for the AppSec policy.
  - `onlyApplyToAiScanner` (boolean): When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
  - `scope` (`PolicyScope`, required)
  - `suggestionId` (string): Unique identifier for the suggested policy to link this policy to.
  - `triggers` (`AppsecPolicyTriggersandActions`, required)
  - `userSbac` (array of number double): Asset group IDs representing the user's scoped-based access control (SBAC) permissions at the time the policy is created. Controls which asset groups the policy applies to based on the creator's access. When empty, the policy applies to all user scoped asset groups.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `AppsecPolicyTriggersandActions` (object): Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - `ciImage` (object, required): Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI image.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI image in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `cicd` (object, required, minProperties 1, maxProperties 3): Configuration for the CI Code trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI/CD pipeline.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Code Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `ide` (object, required): Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
    - `actions` (object, required): Actions to take when the policy is triggered in the IDE. All actions are required.
      - `reportIde` (boolean, required): Indicates if triggering the policy should show an informative report in the IDE.
    - `isEnabled` (boolean, required): Indicates whether the IDE Scan trigger is enabled.
  - `imageRegistry` (object, required): Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required): Indicates whether the Registry Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `periodic` (object, required, minProperties 1, maxProperties 3): Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
    - `actions` (object, required, minProperties 1, maxProperties 2): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the Periodic Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `pr` (object, required, minProperties 1, maxProperties 3): Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPr` (boolean, required): Indicates if triggering the policy should block the pull request.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
      - `reportPrComment` (boolean, required): Indicates if triggering the policy should create comments on the pull request.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the PR Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `preReceive` (object, required): Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPreReceive` (boolean, required): Indicates if triggering the policy should block the push at the Git pre-receive hook.
      - `reportPreReceive` (boolean, required): Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the pre-receive trigger is enabled.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `PolicyCondition` (object): Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string, required): Defines the field the condition filter should match. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - `SEARCH_TYPE` (`ConditionOperators`, required)
  - `SEARCH_VALUE` (required): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
    - anyOf:
      - (boolean)
      - (number double)
      - (string)
    - (): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
- `PolicyScope` (object): Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Cannot be used if `assetGroupIds` are set. For the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Cannot be used if `assetGroupIds` are set. For the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string, required): Defines the field the matching criteria filter should match. To see which fields are allowed for each type, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - `SEARCH_TYPE` (`ConditionOperators`, required)
  - `SEARCH_VALUE` (required): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
    - anyOf:
      - (boolean)
      - (number double)
      - (string)
    - (): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.

## Get an AppSec policy

[only XSIAM]

> Retrieves a single Application Security policy by ID. Works for both custom and out-of-the-box policies.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Retrieves a single Application Security policy by ID. Works for both custom and out-of-the-box policies.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Retrieves a single Application Security policy by ID. Works for both custom and out-of-the-box policies.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_view\`) set to View.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**GET** `/public_api/appsec/v1/policies/{policyId}` (GetPolicy)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `policyId` (string, required): Unique identifier for the policy
Responses:
- 200: OK. The requested policy.
  - `PublicPolicy`
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 422: Unprocessable Entity. The request is invalid, or no policy exists with the specified ID (this endpoint returns `422`, not `404`, for an unknown policy ID).
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

Schemas:
- `PublicPolicy` (object): A policy as returned by the API.
  - A policy as returned by the API.
  - `assetGroupIds` (array of number double): IDs of the asset groups the policy applies to. When empty, the policy applies to all asset groups.
  - `conditions` (required): Conditions that select the findings the policy applies to. Every clause must include a `Finding Type` field.
    - allOf:
      - `CortexCondition`
    - (): Conditions that select the findings the policy applies to. Every clause must include a `Finding Type` field.
  - `createdBy` (string, required): User or API key that created the policy.
  - `dateCreated` (string): Date and time the policy was created.
  - `dateDeleted` (string): The date and time when the policy was deleted
  - `dateModified` (string): Date and time the policy was last modified.
  - `deletedBy` (string): User or API key that deleted the policy.
  - `description` (string): Description of the policy.
  - `exceptionIds` (array of string, required): IDs of the policy exceptions bound to this policy.
  - `id` (string, required): Unique identifier (UUID) of the policy.
  - `isClonable` (boolean): Whether the policy can be cloned in the console.
  - `isCustom` (boolean, required): `true` for a custom policy; `false` for an out-of-the-box policy. Only custom policies can be updated or deleted.
  - `isEditable` (boolean): Whether the policy can be edited in the console.
  - `lastTriggered` (string): Date and time the policy was last triggered.
  - `modifiedBy` (string): User or API key that last modified the policy.
  - `name` (string, required): Name of the policy. It must be unique.
  - `onlyApplyToAiScanner` (boolean): When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
  - `overrideIssueSeverity` (): Severity assigned to issues created by this policy, replacing the finding severity.
    - allOf:
      - `PolicyOverrideIssueSeverity`
    - (): Severity assigned to issues created by this policy, replacing the finding severity.
  - `policyType` (string): Category of the policy, such as `code_image_scanners` or `cicd_configuration_scanners`.
  - `relatedDetectionRules` (array of string, required): Detection rules related to the policy. Derived from `conditions`; you normally do not set it.
  - `scope` (required): Scope that selects the assets the policy applies to, such as repositories, applications and asset groups.
    - allOf:
      - `CortexCondition`
    - (): Scope that selects the assets the policy applies to, such as repositories, applications and asset groups.
  - `scopeFields` (): The scope fields that can be used in the policy scope.
    - allOf:
      - `ScopeFieldsDefinition`
    - (): The scope fields that can be used in the policy scope.
  - `status` (required): Whether the policy is enabled or disabled.
    - allOf:
      - `PolicyStatus`
    - (): Whether the policy is enabled or disabled.
  - `suggestionHash` (string): Identifier of the policy suggestion this policy was created from.
  - `suggestionId` (string): ID of the policy suggestion this policy was created from.
  - `triggers` (required): The scan stages at which the policy is evaluated, and the actions taken at each stage.
    - allOf:
      - `AppsecPolicyTriggersandActions`
    - (): The scan stages at which the policy is evaluated, and the actions taken at each stage.
  - `version` (number double, required): Version of the policy. It increases by one with each update.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `ApplicationsScopeField` (string, enum: application_business_criticality, application_business_owner, application_business_unit): Scope field that selects assets by application attributes. - `application_business_criticality` — Business criticality of the application. - `application_business_owner` — Business owner of the application. - `application_business_unit` — Business unit of the application.
  - (string, enum: application_business_criticality, application_business_owner, application_business_unit): Scope field that selects assets by application attributes. - `application_business_criticality` — Business criticality of the application. - `application_business_owner` — Business owner of the application. - `application_business_unit` — Business unit of the application.
- `AppsecPolicyTriggersandActions` (object): Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - `ciImage` (object, required): Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI image.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI image in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `cicd` (object, required, minProperties 1, maxProperties 3): Configuration for the CI Code trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI/CD pipeline.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Code Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `ide` (object, required): Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
    - `actions` (object, required): Actions to take when the policy is triggered in the IDE. All actions are required.
      - `reportIde` (boolean, required): Indicates if triggering the policy should show an informative report in the IDE.
    - `isEnabled` (boolean, required): Indicates whether the IDE Scan trigger is enabled.
  - `imageRegistry` (object, required): Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required): Indicates whether the Registry Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `periodic` (object, required, minProperties 1, maxProperties 3): Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
    - `actions` (object, required, minProperties 1, maxProperties 2): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the Periodic Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `pr` (object, required, minProperties 1, maxProperties 3): Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPr` (boolean, required): Indicates if triggering the policy should block the pull request.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
      - `reportPrComment` (boolean, required): Indicates if triggering the policy should create comments on the pull request.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the PR Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `preReceive` (object, required): Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPreReceive` (boolean, required): Indicates if triggering the policy should block the push at the Git pre-receive hook.
      - `reportPreReceive` (boolean, required): Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the pre-receive trigger is enabled.
- `CICDOnlyScopeField` (string, enum: cicd_instance_id, cicd_instance_name, cicd_pipeline_id, cicd_pipeline_name, collaborator_email, collaborator_inactive_days, collaborator_mfa_enabled, collaborator_name, repository_organization, repository_organization_name): Scope field that applies only to CI/CD related assets. - `cicd_instance_id` — ID of the CI/CD instance. - `cicd_instance_name` — Name of the CI/CD instance. - `cicd_pipeline_id` — ID of the CI/CD pipeline. - `cicd_pipeline_name` — Name of the CI/CD pipeline. - `collaborator_email` — Email address of the collaborator. - `collaborator_inactive_days` — Number of days the collaborator has been inactive. - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled. - `collaborator_name` — Name of the collaborator. - `repository_organization` — ID of the repository organization. - `repository_organization_name` — Name of the repository organization.
  - (string, enum: cicd_instance_id, cicd_instance_name, cicd_pipeline_id, cicd_pipeline_name, collaborator_email, collaborator_inactive_days, collaborator_mfa_enabled, collaborator_name, repository_organization, repository_organization_name): Scope field that applies only to CI/CD related assets. - `cicd_instance_id` — ID of the CI/CD instance. - `cicd_instance_name` — Name of the CI/CD instance. - `cicd_pipeline_id` — ID of the CI/CD pipeline. - `cicd_pipeline_name` — Name of the CI/CD pipeline. - `collaborator_email` — Email address of the collaborator. - `collaborator_inactive_days` — Number of days the collaborator has been inactive. - `collaborator_mfa_enabled` — Whether the collaborator has multi-factor authentication enabled. - `collaborator_name` — Name of the collaborator. - `repository_organization` — ID of the repository organization. - `repository_organization_name` — Name of the repository organization.
- `CodeOnlyScopeField` (string, enum: has_access_sensitive_data, has_deployed_assets, has_internet_exposed, has_leverage_privileged_capabilities, image_names, repository_labels, source_branch): Scope field that applies only to code repository assets. - `has_access_sensitive_data` — Whether the repository has access to sensitive data. - `has_deployed_assets` — Whether the repository has deployed assets. - `has_internet_exposed` — Whether the repository is internet exposed. - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities. - `image_names` — Names of the images built from the repository. - `repository_labels` — Labels assigned to the repository. - `source_branch` — Source branch of the scan.
  - (string, enum: has_access_sensitive_data, has_deployed_assets, has_internet_exposed, has_leverage_privileged_capabilities, image_names, repository_labels, source_branch): Scope field that applies only to code repository assets. - `has_access_sensitive_data` — Whether the repository has access to sensitive data. - `has_deployed_assets` — Whether the repository has deployed assets. - `has_internet_exposed` — Whether the repository is internet exposed. - `has_leverage_privileged_capabilities` — Whether the repository leverages privileged capabilities. - `image_names` — Names of the images built from the repository. - `repository_labels` — Labels assigned to the repository. - `source_branch` — Source branch of the scan.
- `CommonScopeField` (string, enum: asset_tags, asset_type_id, business_application_names, category, is_public_repository, repository_id, repository_name, repository_provider, xdm__asset__tags): Scope field that applies to both code and CI/CD assets. - `asset_tags` — Tags assigned to the asset. - `asset_type_id` — Type of the asset. - `business_application_names` — Names of the business applications the asset belongs to. - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`. - `is_public_repository` — Whether the repository is public. - `repository_id` — ID of the repository. - `repository_name` — Name of the repository. - `repository_provider` — Git provider of the repository. - `xdm__asset__tags` — Asset tags in the Cortex data model.
  - (string, enum: asset_tags, asset_type_id, business_application_names, category, is_public_repository, repository_id, repository_name, repository_provider, xdm__asset__tags): Scope field that applies to both code and CI/CD assets. - `asset_tags` — Tags assigned to the asset. - `asset_type_id` — Type of the asset. - `business_application_names` — Names of the business applications the asset belongs to. - `category` — Category of the asset, for example `REPOSITORY` or `APPLICATION`. - `is_public_repository` — Whether the repository is public. - `repository_id` — ID of the repository. - `repository_name` — Name of the repository. - `repository_provider` — Git provider of the repository. - `xdm__asset__tags` — Asset tags in the Cortex data model.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `DefaultScopeField` (string, enum: xdm__asset__id, xdm__asset__name): Scope field that is available by default on every finding. - `xdm__asset__id` — ID of the asset in the Cortex data model. - `xdm__asset__name` — Name of the asset in the Cortex data model.
  - (string, enum: xdm__asset__id, xdm__asset__name): Scope field that is available by default on every finding. - `xdm__asset__id` — ID of the asset in the Cortex data model. - `xdm__asset__name` — Name of the asset in the Cortex data model.
- `DriftOnlyScopeField` (string, enum: cloud_account, cloud_region): Scope field that applies only to infrastructure-as-code drift findings. - `cloud_account` — Cloud account of the drifted resource. - `cloud_region` — Cloud region of the drifted resource.
  - (string, enum: cloud_account, cloud_region): Scope field that applies only to infrastructure-as-code drift findings. - `cloud_account` — Cloud account of the drifted resource. - `cloud_region` — Cloud region of the drifted resource.
- `PolicyOverrideIssueSeverity` (string, enum: Critical, High, Low, Medium): Severity to assign to issues that a policy creates. - `Critical` — Critical severity. - `High` — High severity. - `Low` — Low severity. - `Medium` — Medium severity.
  - (string, enum: Critical, High, Low, Medium): Severity to assign to issues that a policy creates. - `Critical` — Critical severity. - `High` — High severity. - `Low` — Low severity. - `Medium` — Medium severity.
- `PolicyStatus` (string, default `enabled`, enum: disabled, enabled): Current status of the policy.
  - (string, default `enabled`, enum: disabled, enabled): Current status of the policy.
- `ScopeFieldsDefinition` (object): The scope fields that you can use in a policy `scope`, grouped by the context they apply to.
  - The scope fields that you can use in a policy `scope`, grouped by the context they apply to.
  - `applicationsScopeFields` (array of `ApplicationsScopeField`, required): Fields that select assets by application attributes.
  - `cicdOnlyScopeFields` (array of `CICDOnlyScopeField`, required): Fields that apply only to CI/CD related assets.
  - `codeOnlyScopeFields` (array of `CodeOnlyScopeField`, required): Fields that apply only to code repository assets.
  - `commonScopeFields` (array of `CommonScopeField`, required): Fields that apply to both code and CI/CD assets.
  - `defaultScopeFields` (array of `DefaultScopeField`, required): Fields that are available by default on every finding.
  - `driftOnlyScopeFields` (array of `DriftOnlyScopeField`, required): Fields that apply only to infrastructure-as-code drift findings.

## Update an AppSec policy

[only XSIAM]

> Updates a custom policy. Out-of-the-box policies cannot be updated.\
> \
> The request body must include a valid, non-empty \`conditions\` object, even when you only change another field. All other fields are optional, and fields you omit keep their current values. For example, to disable a policy, send \`enabled: false\` together with the policy's \`conditions\`.\
> \
> When you disable a policy, open issues that matched only that policy are auto-resolved on the next scan, and the API returns a policy impact notice (\`200\`). To preview the effect without disabling the policy, set \`estimateIssuesImpactOnly=true\`; this is supported only when the body sets \`enabled: false\`. Any other update returns \`204\` with no body.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Updates a custom policy. Out-of-the-box policies cannot be updated.\
> \
> The request body must include a valid, non-empty \`conditions\` object, even when you only change another field. All other fields are optional, and fields you omit keep their current values. For example, to disable a policy, send \`enabled: false\` together with the policy's \`conditions\`.\
> \
> When you disable a policy, open issues that matched only that policy are auto-resolved on the next scan, and the API returns a policy impact notice (\`200\`). To preview the effect without disabling the policy, set \`estimateIssuesImpactOnly=true\`; this is supported only when the body sets \`enabled: false\`. Any other update returns \`204\` with no body.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Updates a custom policy. Out-of-the-box policies cannot be updated.\
> \
> The request body must include a valid, non-empty \`conditions\` object, even when you only change another field. All other fields are optional, and fields you omit keep their current values. For example, to disable a policy, send \`enabled: false\` together with the policy's \`conditions\`.\
> \
> When you disable a policy, open issues that matched only that policy are auto-resolved on the next scan, and the API returns a policy impact notice (\`200\`). To preview the effect without disabling the policy, set \`estimateIssuesImpactOnly=true\`; this is supported only when the body sets \`enabled: false\`. Any other update returns \`204\` with no body.\
> \
> For the fields you can use in \`conditions\` and \`scope\`, see the \[Supported Condition Fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) and \[Supported Scope Fields]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) tables.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**PUT** `/public_api/appsec/v1/policies/{policyId}` (UpdatePolicy)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `policyId` (string, required): Unique identifier for the policy
Query parameters: `estimateIssuesImpactOnly` (boolean, default `false`): When `true`, the API only estimates the impact and returns a policy impact notice. The policy is **not** disabled. When `false` or omitted, the change is applied.
Request body (application/json, required):
- `UpdateRequest`
Responses:
- 200: OK. The policy was disabled, or the impact of disabling it was estimated. The body is a policy impact notice.
  - `PolicyImpactNotice`
- 204: No Content. The policy was updated without being disabled (for example, it was enabled or its description changed). The response has no body.
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 403: Forbidden. The policy is an out-of-the-box policy; only custom policies can be changed or deleted.
  - `ErrorResponse`
- 422: Unprocessable Entity. The policy ID is unknown, the body is invalid, `conditions` is missing, or `estimateIssuesImpactOnly=true` was sent without `enabled: false`. If `exceptionIds` contains an ID that cannot be linked, the response lists the reason for each ID: `rejected`: the exception isn't approved yet (it's pending approval) or it was rejected.
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

Schemas:
- `UpdateRequest` ()
  - `Partial_BasePolicyRequest`
- `PolicyImpactNotice` (object): Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
  - Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
  - `estimate_only` (boolean, required): `true` when the request was an estimate (`estimateIssuesImpactOnly=true`) and the policy was not changed; `false` when the change was applied.
  - `estimated_issues_count` (number double, required): Estimated number of open issues that are affected. `null` when the number cannot be computed; the disable or delete still succeeds.
  - `message` (string, required): Human-readable summary of the action and its effect on open issues. When `estimate_only` is `true` the message states that the policy was not changed.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
- `AppsecPolicyTriggersandActions` (object): Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
  - `ciImage` (object, required): Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI image.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI image in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `cicd` (object, required, minProperties 1, maxProperties 3): Configuration for the CI Code trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockCicd` (boolean, required): Indicates if triggering the policy should block the CI/CD pipeline.
      - `reportCicd` (boolean, required): Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the CI Code Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `ide` (object, required): Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
    - `actions` (object, required): Actions to take when the policy is triggered in the IDE. All actions are required.
      - `reportIde` (boolean, required): Indicates if triggering the policy should show an informative report in the IDE.
    - `isEnabled` (boolean, required): Indicates whether the IDE Scan trigger is enabled.
  - `imageRegistry` (object, required): Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required): Indicates whether the Registry Image Scan trigger is enabled.
    - `overrideIssueSeverity` (required, enum: Critical, High, Medium, Low): Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `periodic` (object, required, minProperties 1, maxProperties 3): Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
    - `actions` (object, required, minProperties 1, maxProperties 2): Actions to take when the policy detects its target risk and the policy is triggered.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the Periodic Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `pr` (object, required, minProperties 1, maxProperties 3): Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPr` (boolean, required): Indicates if triggering the policy should block the pull request.
      - `reportIssue` (boolean, required): Indicates if triggering the policy should create an issue.
      - `reportPrComment` (boolean, required): Indicates if triggering the policy should create comments on the pull request.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the PR Scan trigger is enabled.
    - `overrideIssueSeverity` (enum: Critical, High, Medium, Low): **Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
  - `preReceive` (object, required): Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
    - `actions` (object, required): Actions to take when the policy detects its target risk and the policy is triggered.
      - `blockPreReceive` (boolean, required): Indicates if triggering the policy should block the push at the Git pre-receive hook.
      - `reportPreReceive` (boolean, required): Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
    - `isEnabled` (boolean, required, default `true`): Indicates whether the pre-receive trigger is enabled.
- `ConditionOperators` (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
  - (string, enum: ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, CONTAINS, CONTAINS_IN_LIST, EQ, GT, GTE, IN, JSON_WILDCARD, JSON_WILDCARD_NOT, LTE, LT, NCONTAINS, NEQ, NIN, NOT_CONTAINS_IN_LIST, RANGE, RELATIVE_TIMESTAMP, STARTS_WITH, WILDCARD, WILDCARD_NOT, withinGracePeriod): Condition operator for this filter.
- `ConditionValue` (object): A structured condition value used for range queries or key-value pair matching.
  - A structured condition value used for range queries or key-value pair matching.
  - `from` (number double): The lower bound of a range query.
  - `key` (string): The key for key-value pair matching.
  - `to` (number double): The upper bound of a range query.
  - `value` (string): The value for key-value pair matching.
- `CortexCondition` (object): Condition or scope filter for the policy.
  - Condition or scope filter for the policy.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string): Field the condition filter matches.
  - `SEARCH_TYPE` (`ConditionOperators`)
  - `SEARCH_VALUE` (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
    - anyOf:
      - (boolean)
      - `ConditionValue`
      - (number double)
      - (string)
    - (): The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
- `Partial_BasePolicyRequest` (object)
  - `assetGroupIds` (array of number double): List of asset groups to which the policy applies. If the array is empty, the policy applies to all asset groups.
  - `conditions` (`PolicyCondition`, required)
  - `description` (string): A brief description of the AppSec policy's purpose.
  - `enabled` (boolean): Whether the policy is enabled.
  - `exceptionIds` (array of string): IDs of the policy exceptions bound to this policy. Omit to leave the bindings unchanged, send an empty array to remove all bindings, or send a list to replace the current bindings. Requires the policy exception edit permission. Only `APPROVED`, non-expired exceptions bound in `SPECIFIC` mode can be linked. Any other ID returns `422`, with the reason for each ID: `notFound`, `rejected` (the exception isn't approved yet (it's pending approval) or it was rejected), `expired` or `globalMode`.
  - `name` (string): A unique name for the AppSec policy.
  - `onlyApplyToAiScanner` (boolean): When `true`, the policy matches only findings from the AI Code Security (LLM) scanner.
  - `relatedDetectionRules` (array of string): List of related detection rules.
  - `scope` (`PolicyScope`)
  - `suggestionId` (string): Unique identifier for the suggested policy.
  - `triggers` (`AppsecPolicyTriggersandActions`)
  - `userSbac` (array of number double): Asset group IDs representing the user's scoped-based access control (SBAC) permissions at the time the policy is modified. Controls which asset groups the policy applies to based on the modifier's access. When empty, the policy applies to all asset groups.
- `PolicyCondition` (object): Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string, required): Defines the field the condition filter should match. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
  - `SEARCH_TYPE` (`ConditionOperators`, required)
  - `SEARCH_VALUE` (required): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
    - anyOf:
      - (boolean)
      - (number double)
      - (string)
    - (): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
- `PolicyScope` (object): Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Cannot be used if `assetGroupIds` are set. For the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied. **Note:** * When used in `AND`, all conditions within this array must be met. * When used in `OR`, at least one condition within this array must be met. * Cannot be used if `assetGroupIds` are set. For the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - `AND` (array of `CortexCondition`)
  - `OR` (array of `CortexCondition`)
  - `SEARCH_FIELD` (string, required): Defines the field the matching criteria filter should match. To see which fields are allowed for each type, see the [Supported Scope Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
  - `SEARCH_TYPE` (`ConditionOperators`, required)
  - `SEARCH_VALUE` (required): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
    - anyOf:
      - (boolean)
      - (number double)
      - (string)
    - (): Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.

## Delete an AppSec policy

[only XSIAM]

> Deletes a custom policy. Out-of-the-box policies cannot be deleted.\
> \
> Open issues that matched only the deleted policy are auto-resolved on the next scan. The API returns a policy impact notice. To preview the effect without deleting the policy, set \`estimateIssuesImpactOnly=true\`.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.

[/only]

[only XDR]

> Deletes a custom policy. Out-of-the-box policies cannot be deleted.\
> \
> Open issues that matched only the deleted policy are auto-resolved on the next scan. The API returns a policy impact notice. To preview the effect without deleting the policy, set \`estimateIssuesImpactOnly=true\`.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \*\*Required license:\*\* Cortex XDR Pro per Endpoint with the Cloud Posture add-on, together with the Application Security add-on. Alternatively, a Cloud Runtime Security license together with the Application Security add-on. Available on platform tenants only. Not available for Cortex XDR Prevent, Cortex XDR Pro per GB, or Cortex XDR Pro per TB.

[/only]

[only CLOUD]

> Deletes a custom policy. Out-of-the-box policies cannot be deleted.\
> \
> Open issues that matched only the deleted policy are auto-resolved on the next scan. The API returns a policy impact notice. To preview the effect without deleting the policy, set \`estimateIssuesImpactOnly=true\`.\
> \
> \*\*Required role:\*\* Any role with AppSec Policies (\`app\_sec\_policies\_edit\`) set to Edit.\
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Policies`

**DELETE** `/public_api/appsec/v1/policies/{policyId}` (DeletePolicy)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `policyId` (string, required): Unique identifier for the policy
Query parameters: `estimateIssuesImpactOnly` (boolean, default `false`): When `true`, the API only estimates the impact and returns a policy impact notice. The policy is **not** deleted. When `false` or omitted, the change is applied.
Responses:
- 200: OK. The policy was deleted, or the impact of deleting it was estimated. The body is a policy impact notice.
  - `PolicyImpactNotice`
- 401: Unauthorized. The `Authorization` or `x-xdr-auth-id` header is missing or invalid. The response has no body.
- 403: Forbidden. The policy is an out-of-the-box policy; only custom policies can be changed or deleted.
  - `ErrorResponse`
- 422: Unprocessable Entity. The policy ID is unknown (or the policy is already deleted), or `estimateIssuesImpactOnly` is not a boolean.
  - oneOf:
    - `ErrorResponse`
    - `ValidationErrorResponse`

Schemas:
- `PolicyImpactNotice` (object): Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
  - Describes what happens to open issues when a policy is disabled or deleted. Open issues that matched only that policy are auto-resolved on the next scan, unless they match another active policy.
  - `estimate_only` (boolean, required): `true` when the request was an estimate (`estimateIssuesImpactOnly=true`) and the policy was not changed; `false` when the change was applied.
  - `estimated_issues_count` (number double, required): Estimated number of open issues that are affected. `null` when the number cannot be computed; the disable or delete still succeeds.
  - `message` (string, required): Human-readable summary of the action and its effect on open issues. When `estimate_only` is `true` the message states that the policy was not changed.
- `ErrorResponse` (object): Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - Error returned for a business-rule failure, a permission problem, a conflict, or a missing object.
  - `errorCode` (string, required, not enum: ValidateError, PolicyExceptionValidationError): Error type, for example `BadParamsError`, `ForbiddenError`, `NotFoundError` or `ConflictError`.
  - `message` (string, required): Description of the error.
- `ValidationErrorResponse` (object): Error returned when the request does not match the schema.
  - Error returned when the request does not match the schema.
  - `details` (object, required): The failed fields. Each key is the path of a field, and each value has the validation `message` and the rejected `value`.
    - (any key: object)
      - `message` (string)
      - `value` ()
  - `errorCode` (string, required, enum: ValidateError): Always `ValidateError`.
  - `message` (string, required): Always `Validation Failed`.
