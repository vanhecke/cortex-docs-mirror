# Rules
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../compliance-controls/rules.md`
src: xsiam-api/aspm-cicd-and-application-security/rules, xdr-api/aspm-cicd-and-application-security/rules, cortex-cloud-api/aspm-cicd-and-application-security/rules

APIs for managing rules

## Get AppSec rules

[only XSIAM]

> Get a paginated list of Application Security (AppSec) rules. Supports filtering by enabled state, custom flag, categories, sub-categories, cloud providers, scanners, severities, frameworks, and labels.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a paginated list of Application Security (AppSec) rules. Supports filtering by enabled state, custom flag, categories, sub-categories, cloud providers, scanners, severities, frameworks, and labels.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get a paginated list of Application Security (AppSec) rules. Supports filtering by enabled state, custom flag, categories, sub-categories, cloud providers, scanners, severities, frameworks, and labels.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**GET** `/public_api/appsec/v1/rules` (GetRules)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}; `get-scanner-rule-id` (boolean): Unique identifier for a scanner rule. When set to `true`, the `scannerRuleId` field is included in each rule object returned in the response. If omitted or set to `false`, the `scannerRuleId` field is excluded from the response.
Query parameters: `enabled` (boolean): Filter rules by their enabled state. Set to `true` to return only active rules, or `false` to return only disabled rules. If omitted, rules of both states are returned.; `isCustom` (boolean): Filter rules by type. Set to `true` to return only custom rules, or `false` to return only out-of-the-box rules. If omitted, both rule types are returned.; `categories` (array of string, items enum: AI_ML, LOGGING, KUBERNETES, COMPUTE, STORAGE, PUBLIC, NETWORKING, MONITORING, IAM, API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): Custom AppSec rule category.; `subCategories` (array of string): Filter rules by subcategory. Subcategories further classify the type of security issue within a category and are applicable to `IAC` rules only. The supported subcategory values depend on the selected categories filter. `CICD`, `SCA`, and `SECRETS` rules do not have subcategories and are retured with a `null` value.; `cloudProviders` (array of string, items enum: ALIBABA_CLOUD, AWS, AZURE, GCP, IBM, ORACLE, OTHER): Cloud provider associated with the rule.; `scanners` (array of `Scanner`): Filter rules by the type of security scanner used to detect findings.; `severities` (array of `Severity`): The priority level assigned to findings identified by the rule; `frameworks` (array of `FrameworkName`): Filter rules by the IaC framework or language they apply to. Returns only rules that have a definition for at least one of the specified frameworks.; `labels` (array of string): Filter rules by one or more labels. Returns only rules that have all specified labels assigned.; `offset` (number double, default `0`): The number of rules to skip before returning results. Used for pagination together with `limit`. Set to 0 to start from the first result.; `limit` (number double, default `100`): The maximum number of rules to return per page. Used for pagination together with `offset`.; `sortBy` (string, default `name`, enum: created_at, name, labels): The field by which to sort the returned rules.; `sortOrder` (`SortDirection`): The sort direction for the results. Use `1` for ascending order and `-1` for descending order.
Responses:
- 200: Ok
  - `GetRulesResponseObject`

Schemas:
- `Scanner` (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
  - (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
- `Severity` (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule
  - (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule
- `FrameworkName` (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
  - (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
- `SortDirection` (integer, enum: -1, 1)
  - (integer, enum: -1, 1)
- `GetRulesResponseObject` (object)
  - `nextOffset` (number): The offset to use in the next request to retrieve the next page of results. Returns `null` if there are no more results.
  - `offset` (number): The starting position of the current page of results.
  - `rules` (array of `DetectionRule`)
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
- `ComplianceStandard` (object): An array of compliance standards associated with this rule.
  - An array of compliance standards associated with this rule.
  - `controls` (array of `Control`)
  - `standardName` (string): The name of the compliance framework or standard that this rule is mapped to.
- `Control` (object): An array of individual controls within the compliance standard that this rule satisfies.
  - An array of individual controls within the compliance standard that this rule satisfies.
  - `controlDefinition` (string, required): A description of what the compliance control requires or validates.
  - `controlName` (string, required): The name or identifier of the compliance control.
- `DetectionRule` (object): Details of the Application Security rule
  - Details of the Application Security rule
  - `category` (string): Custom Appsec rule category.
  - `cloudProvider` (`CloudProvider`)
  - `complianceStandards` (`ComplianceStandard`)
  - `createdAt` (string date-time): The timestamp when the AppSec rule was created.
  - `cspmRuleId` (string): The ID of the mapped Cloud Security rule. When set, findings from this AppSec rule are correlated with the corresponding Cloud Security rule. Returns `null` if no rule is mapped.
  - `cspmTypeId` (number): The numeric type identifier of the mapped Cloud Security rule. Returned only when the AppSec rule is linked to a rule via `cspmRuleId`.
  - `description` (string): The rule description.
  - `detectionMethod` (string): Security scanner used to detect findings for this rule.
  - `docLink` (string): A URL linking to the relevant Cortex documentation page.
  - `domain` (string): The domain associated with the rule.
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string)
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `findingTypeName` (string): Display name of the finding type associated with this rule. Matches the rule `name` for custom rules.
  - `frameworks` (array of `Frameworks`)
  - `id` (string): Unique identifier of the AppSec rule.
  - `isCustom` (boolean): Indicates whether the rule is a custom rule created by the user (true) or an out-of-the-box rule (false).
  - `isEnabled` (boolean): Indicates whether the rule is currently active and will generate findings during scans.
  - `labels` (array of string): Labels assigned to the rule.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactic identifiers associated with this rule. Returns an empty array if no tactics are mapped.
  - `mitreTechniques` (array of string): The MITRE ATT&CK technique identifiers associated with this rule. Returns an empty array if no techniques are mapped.
  - `name` (string): Name of the Appsec rule.
  - `owner` (string): The internal service owner of the rule.
  - `scanner` (`Scanner`)
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief summary of the rule. If not provided, this field is null.
  - `subCategory` (string): Custom rule subcategory.
  - `updatedAt` (string date-time): The timestamp when the AppSec rule was last modified.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
  - (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
- `FrameworkDetails` (object)
  - `definition` (string): The rule definition.
  - `definition_link` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`)
  - `remediation_description` (string): The remediation steps that will appear on the Appsec rule's findings.
  - `remediation_ids` (array of string): The IDs of related remediation resources.
  - `resource_types` (array of string): The resource types associated with the rule.
- `Frameworks` (object): Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - `frameworkDetails` ()
    - allOf:
      - `FrameworkDetails`

## Create an AppSec rule

[only XSIAM]

> Create a new Application Security Rule. Application Security rules are designed to detect security threats within your application security environment. Application Security rules identify and flag issues based on predefined criteria.\
> \
> \*\*Limitation\*\*: This API supports creating custom rules only for \*\*IaC Security\*\* and \*\*Secrets Security\*\*. CI/CD Security custom rules are \*\*not\*\* supported.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Create a new Application Security Rule. Application Security rules are designed to detect security threats within your application security environment. Application Security rules identify and flag issues based on predefined criteria.\
> \
> \*\*Limitation\*\*: This API supports creating custom rules only for \*\*IaC Security\*\* and \*\*Secrets Security\*\*. CI/CD Security custom rules are \*\*not\*\* supported.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Create a new Application Security Rule. Application Security rules are designed to detect security threats within your application security environment. Application Security rules identify and flag issues based on predefined criteria.\
> \
> \*\*Limitation\*\*: This API supports creating custom rules only for \*\*IaC Security\*\* and \*\*Secrets Security\*\*. CI/CD Security custom rules are \*\*not\*\* supported.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**POST** `/public_api/appsec/v1/rules` (CreateCustomRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateOrModifyCustomRuleRequestParams`
Responses:
- 201: Created. A new resource was created successfully.
  - `DetectionRule`
- 400: Bad Request
  - `errorCode` (string): The HTTP error category. Indicates the general type of error that occurred.
  - `message` (string): A human-readable message with specific details about why the request failed.

Schemas:
- `CreateOrModifyCustomRuleRequestParams` (object): Define the Application Security custom rule. The `category` option should match your selection for `scanner`.
  - Define the Application Security custom rule. The `category` option should match your selection for `scanner`.
  - `category` (required)
    - anyOf:
      - `CustomRuleIacCategory`
      - `CustomRuleSecretsCategory`
  - `clonedFromRuleId` (string): Optional. ID of the source rule from which this rule was cloned. This field is present only for cloned rules.
  - `cspmRuleId` (string): The unique identifier of the Cloud Security rule to which the custom Application Security rule will be mapped. Applicable only when `scanner` is set to `IAC`.
  - `description` (string): Description of the rule
  - `frameworks` (`FrameworkRequestParams`, required)
  - `labels` (array of string): Labels to be assigned to the rule
  - `name` (string, required): A unique name for the Appsec rule.
  - `scanner` (`CustomRuleScanner`, required)
  - `severity` (`Severity`, required)
  - `subCategory` (`CustomRuleIacSubCategory`, required)
- `DetectionRule` (object): Details of the Application Security rule
  - Details of the Application Security rule
  - `category` (string): Custom Appsec rule category.
  - `cloudProvider` (`CloudProvider`)
  - `complianceStandards` (`ComplianceStandard`)
  - `createdAt` (string date-time): The timestamp when the AppSec rule was created.
  - `cspmRuleId` (string): The ID of the mapped Cloud Security rule. When set, findings from this AppSec rule are correlated with the corresponding Cloud Security rule. Returns `null` if no rule is mapped.
  - `cspmTypeId` (number): The numeric type identifier of the mapped Cloud Security rule. Returned only when the AppSec rule is linked to a rule via `cspmRuleId`.
  - `description` (string): The rule description.
  - `detectionMethod` (string): Security scanner used to detect findings for this rule.
  - `docLink` (string): A URL linking to the relevant Cortex documentation page.
  - `domain` (string): The domain associated with the rule.
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string)
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `findingTypeName` (string): Display name of the finding type associated with this rule. Matches the rule `name` for custom rules.
  - `frameworks` (array of `Frameworks`)
  - `id` (string): Unique identifier of the AppSec rule.
  - `isCustom` (boolean): Indicates whether the rule is a custom rule created by the user (true) or an out-of-the-box rule (false).
  - `isEnabled` (boolean): Indicates whether the rule is currently active and will generate findings during scans.
  - `labels` (array of string): Labels assigned to the rule.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactic identifiers associated with this rule. Returns an empty array if no tactics are mapped.
  - `mitreTechniques` (array of string): The MITRE ATT&CK technique identifiers associated with this rule. Returns an empty array if no techniques are mapped.
  - `name` (string): Name of the Appsec rule.
  - `owner` (string): The internal service owner of the rule.
  - `scanner` (`Scanner`)
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief summary of the rule. If not provided, this field is null.
  - `subCategory` (string): Custom rule subcategory.
  - `updatedAt` (string date-time): The timestamp when the AppSec rule was last modified.
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
- `ComplianceStandard` (object): An array of compliance standards associated with this rule.
  - An array of compliance standards associated with this rule.
  - `controls` (array of `Control`)
  - `standardName` (string): The name of the compliance framework or standard that this rule is mapped to.
- `Control` (object): An array of individual controls within the compliance standard that this rule satisfies.
  - An array of individual controls within the compliance standard that this rule satisfies.
  - `controlDefinition` (string, required): A description of what the compliance control requires or validates.
  - `controlName` (string, required): The name or identifier of the compliance control.
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): Custom rule IaC category. Applicable only when `scanner` is set to `IAC`.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): Custom rule IaC category. Applicable only when `scanner` is set to `IAC`.
- `CustomRuleIacSubCategory` (string, enum: GUARDRAILS, RISKY_MODELS, PUBLIC_EXPOSURE, PERMISSIONS, ENCRYPTION, RETENTION, FORMATS, DISABLED_OR_MISSING, UNDER_USE, NETWORK_POLICIES, ACCESS_CONTROL, LOGGING_AND_MONITORING, RESOURCE_MANAGEMENT, NATIVE_SECURITY_CONTROLS, MANAGEMENT_SERVICES_EXPOSURE, OVERPROVISIONED, STARTUP_SCRIPT_LEAKS, DEFAULT_CREDENTIALS_OR_AUTH, UNSANCTIONED_RESOURCE_OR_TYPE, BACKUPS, VERSIONING, REPLICATION, ALERTING, REDUNDANCY, ADMIN_INTERFACES, DATABASE_ENDPOINTS, STORAGE_BUCKETS, APIS, SENSITIVE_PORTS, LOAD_BALANCING, INGRESS_CONTROLS, EGRESS_CONTROLS, ENCRYPTION_AND_PROTOCOLS, VPC_VCN_VNET, FLOW_LOGS, TAGS_AND_METADATA, RESOURCE_HEALTH, PERFORMANCE_MONITORING, ALERTING_AND_NOTIFICATIONS, UNINTEGRATED, STORAGE, OVERLY_PERMISSIVE, UNUSED, CREDENTIAL_EXPOSURE, MFA, ROLE_SEPARATION, SHARED, EXPIRED_KEY_CONTROLS, AUTHENTICATION_POLICIES): Custom rule subcategory. The supported values depend on the selected category. Refer to the following table for the valid subcategories for each category. Note: This field is applicable only when `scanner` is set to `IAC`. ## Category and Subcategory Table for IaC Scanner | Category | Subcategory | |----------|-------------| | AI and Machine Learning (`AI_ML`) | Guardrails (`GUARDRAILS`) | | AI and Machine Learning (`AI_ML`) | Risky models (`RISKY_MODELS`) | | AI and Machine Learning (`AI_ML`) | Public Exposure (`PUBLIC_EXPOSURE`) | | AI and Machine Learning (`AI_ML`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Encryption (`ENCRYPTION`) | | Logging (`LOGGING`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Retention (`RETENTION`) | | Logging (`LOGGING`) | Formats (`FORMATS`) | | Logging (`LOGGING`) | Disabled or missing (`DISABLED_OR_MISSING`) | | Logging (`LOGGING`) | Public Exposure (`PUBLIC_EXPOSURE`) | | Logging (`LOGGING`) | Under Use (`UNDER_USE`) | | Kubernetes (`KUBERNETES`) | Network Policies (`NETWORK_POLICIES`) | | Kubernetes (`KUBERNETES`) | Access Control (`ACCESS_CONTROL`) | | Kubernetes (`KUBERNETES`) | Logging and Monitoring (`LOGGING_AND_MONITORING`) | | Kubernetes (`KUBERNETES`) | Resource Management (`RESOURCE_MANAGEMENT`) | | Kubernetes (`KUBERNETES`) | Native Security Controls (`NATIVE_SECURITY_CONTROLS`) | | Kubernetes (`KUBERNETES`) | Management Services Exposure (`MANAGEMENT_SERVICES_EXPOSURE`) | | Compute (`COMPUTE`) | Overprovisioned (`OVERPROVISIONED`) | | Compute (`COMPUTE`) | Startup Script Leaks (`STARTUP_SCRIPT_LEAKS`) | | Compute (`COMPUTE`) | Default Credentials or Auth (`DEFAULT_CREDENTIALS_OR_AUTH`) | | Compute (`COMPUTE`) | Unsanctioned Resource or Type (`UNSANCTIONED_RESOURCE_OR_TYPE`) | | Storage (`STORAGE`) | Encryption (`ENCRYPTION`) | | Storage (`STORAGE`) | Permissions (`PERMISSIONS`) | | Storage (`STORAGE`) | Backups (`BACKUPS`) | | Storage (`STORAGE`) | Versioning (`VERSIONING`) | | Storage (`STORAGE`) | Replication (`REPLICATION`) | | Storage (`STORAGE`) | Alerting (`ALERTING`) | | Storage (`STORAGE`) | Redundancy (`REDUNDANCY`) | | Public (`PUBLIC`) | Admin Interfaces (`ADMIN_INTERFACES`) | | Public (`PUBLIC`) | Database Endpoints (`DATABASE_ENDPOINTS`) | | Public (`PUBLIC`) | Storage Buckets (`STORAGE_BUCKETS`) | | Public (`PUBLIC`) | APIs (`APIS`) | | Public (`PUBLIC`) | Sensitive Ports (`SENSITIVE_PORTS`) | | Networking (`NETWORKING`) | Load Balancing (`LOAD_BALANCING`) | | Networking (`NETWORKING`) | Ingress Controls (`INGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Egress Controls (`EGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Encryption and Protocols (`ENCRYPTION_AND_PROTOCOLS`) | | Networking (`NETWORKING`) | VPC/VCN/VNET (`VPC_VCN_VNET`) | | Networking (`NETWORKING`) | Flow Logs (`FLOW_LOGS`) | | Monitoring (`MONITORING`) | Tags and metadata (`TAGS_AND_METADATA`) | | Monitoring (`MONITORING`) | Resource Health (`RESOURCE_HEALTH`) | | Monitoring (`MONITORING`) | Performance Monitoring (`PERFORMANCE_MONITORING`) | | Monitoring (`MONITORING`) | Alerting and Notifications (`ALERTING_AND_NOTIFICATIONS`) | | Monitoring (`MONITORING`) | Unintegrated (`UNINTEGRATED`) | | Monitoring (`MONITORING`) | Storage (`STORAGE`) | | IAM (`IAM`) | Overly Permissive (`OVERLY_PERMISSIVE`) | | IAM (`IAM`) | Unused (`UNUSED`) | | IAM (`IAM`) | Credential Exposure (`CREDENTIAL_EXPOSURE`) | | IAM (`IAM`) | MFA (`MFA`) | | IAM (`IAM`) | Role Separation (`ROLE_SEPARATION`) | | IAM (`IAM`) | Shared (`SHARED`) | | IAM (`IAM`) | Expired Key Controls (`EXPIRED_KEY_CONTROLS`) | | IAM (`IAM`) | Authentication Policies (`AUTHENTICATION_POLICIES`) |
  - (string, enum: GUARDRAILS, RISKY_MODELS, PUBLIC_EXPOSURE, PERMISSIONS, ENCRYPTION, RETENTION, FORMATS, DISABLED_OR_MISSING, UNDER_USE, NETWORK_POLICIES, ACCESS_CONTROL, LOGGING_AND_MONITORING, RESOURCE_MANAGEMENT, NATIVE_SECURITY_CONTROLS, MANAGEMENT_SERVICES_EXPOSURE, OVERPROVISIONED, STARTUP_SCRIPT_LEAKS, DEFAULT_CREDENTIALS_OR_AUTH, UNSANCTIONED_RESOURCE_OR_TYPE, BACKUPS, VERSIONING, REPLICATION, ALERTING, REDUNDANCY, ADMIN_INTERFACES, DATABASE_ENDPOINTS, STORAGE_BUCKETS, APIS, SENSITIVE_PORTS, LOAD_BALANCING, INGRESS_CONTROLS, EGRESS_CONTROLS, ENCRYPTION_AND_PROTOCOLS, VPC_VCN_VNET, FLOW_LOGS, TAGS_AND_METADATA, RESOURCE_HEALTH, PERFORMANCE_MONITORING, ALERTING_AND_NOTIFICATIONS, UNINTEGRATED, STORAGE, OVERLY_PERMISSIVE, UNUSED, CREDENTIAL_EXPOSURE, MFA, ROLE_SEPARATION, SHARED, EXPIRED_KEY_CONTROLS, AUTHENTICATION_POLICIES): Custom rule subcategory. The supported values depend on the selected category. Refer to the following table for the valid subcategories for each category. Note: This field is applicable only when `scanner` is set to `IAC`. ## Category and Subcategory Table for IaC Scanner | Category | Subcategory | |----------|-------------| | AI and Machine Learning (`AI_ML`) | Guardrails (`GUARDRAILS`) | | AI and Machine Learning (`AI_ML`) | Risky models (`RISKY_MODELS`) | | AI and Machine Learning (`AI_ML`) | Public Exposure (`PUBLIC_EXPOSURE`) | | AI and Machine Learning (`AI_ML`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Encryption (`ENCRYPTION`) | | Logging (`LOGGING`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Retention (`RETENTION`) | | Logging (`LOGGING`) | Formats (`FORMATS`) | | Logging (`LOGGING`) | Disabled or missing (`DISABLED_OR_MISSING`) | | Logging (`LOGGING`) | Public Exposure (`PUBLIC_EXPOSURE`) | | Logging (`LOGGING`) | Under Use (`UNDER_USE`) | | Kubernetes (`KUBERNETES`) | Network Policies (`NETWORK_POLICIES`) | | Kubernetes (`KUBERNETES`) | Access Control (`ACCESS_CONTROL`) | | Kubernetes (`KUBERNETES`) | Logging and Monitoring (`LOGGING_AND_MONITORING`) | | Kubernetes (`KUBERNETES`) | Resource Management (`RESOURCE_MANAGEMENT`) | | Kubernetes (`KUBERNETES`) | Native Security Controls (`NATIVE_SECURITY_CONTROLS`) | | Kubernetes (`KUBERNETES`) | Management Services Exposure (`MANAGEMENT_SERVICES_EXPOSURE`) | | Compute (`COMPUTE`) | Overprovisioned (`OVERPROVISIONED`) | | Compute (`COMPUTE`) | Startup Script Leaks (`STARTUP_SCRIPT_LEAKS`) | | Compute (`COMPUTE`) | Default Credentials or Auth (`DEFAULT_CREDENTIALS_OR_AUTH`) | | Compute (`COMPUTE`) | Unsanctioned Resource or Type (`UNSANCTIONED_RESOURCE_OR_TYPE`) | | Storage (`STORAGE`) | Encryption (`ENCRYPTION`) | | Storage (`STORAGE`) | Permissions (`PERMISSIONS`) | | Storage (`STORAGE`) | Backups (`BACKUPS`) | | Storage (`STORAGE`) | Versioning (`VERSIONING`) | | Storage (`STORAGE`) | Replication (`REPLICATION`) | | Storage (`STORAGE`) | Alerting (`ALERTING`) | | Storage (`STORAGE`) | Redundancy (`REDUNDANCY`) | | Public (`PUBLIC`) | Admin Interfaces (`ADMIN_INTERFACES`) | | Public (`PUBLIC`) | Database Endpoints (`DATABASE_ENDPOINTS`) | | Public (`PUBLIC`) | Storage Buckets (`STORAGE_BUCKETS`) | | Public (`PUBLIC`) | APIs (`APIS`) | | Public (`PUBLIC`) | Sensitive Ports (`SENSITIVE_PORTS`) | | Networking (`NETWORKING`) | Load Balancing (`LOAD_BALANCING`) | | Networking (`NETWORKING`) | Ingress Controls (`INGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Egress Controls (`EGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Encryption and Protocols (`ENCRYPTION_AND_PROTOCOLS`) | | Networking (`NETWORKING`) | VPC/VCN/VNET (`VPC_VCN_VNET`) | | Networking (`NETWORKING`) | Flow Logs (`FLOW_LOGS`) | | Monitoring (`MONITORING`) | Tags and metadata (`TAGS_AND_METADATA`) | | Monitoring (`MONITORING`) | Resource Health (`RESOURCE_HEALTH`) | | Monitoring (`MONITORING`) | Performance Monitoring (`PERFORMANCE_MONITORING`) | | Monitoring (`MONITORING`) | Alerting and Notifications (`ALERTING_AND_NOTIFICATIONS`) | | Monitoring (`MONITORING`) | Unintegrated (`UNINTEGRATED`) | | Monitoring (`MONITORING`) | Storage (`STORAGE`) | | IAM (`IAM`) | Overly Permissive (`OVERLY_PERMISSIVE`) | | IAM (`IAM`) | Unused (`UNUSED`) | | IAM (`IAM`) | Credential Exposure (`CREDENTIAL_EXPOSURE`) | | IAM (`IAM`) | MFA (`MFA`) | | IAM (`IAM`) | Role Separation (`ROLE_SEPARATION`) | | IAM (`IAM`) | Shared (`SHARED`) | | IAM (`IAM`) | Expired Key Controls (`EXPIRED_KEY_CONTROLS`) | | IAM (`IAM`) | Authentication Policies (`AUTHENTICATION_POLICIES`) |
- `CustomRuleScanner` (string, enum: IAC, SECRETS): The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
  - (string, enum: IAC, SECRETS): The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): Custom rule secret category. Applicable only when `scanner` is set to `SECRETS`.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): Custom rule secret category. Applicable only when `scanner` is set to `SECRETS`.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
  - (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
- `FrameworkDetails` (object)
  - `definition` (string): The rule definition.
  - `definition_link` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`)
  - `remediation_description` (string): The remediation steps that will appear on the Appsec rule's findings.
  - `remediation_ids` (array of string): The IDs of related remediation resources.
  - `resource_types` (array of string): The resource types associated with the rule.
- `FrameworkName` (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
  - (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
- `FrameworkRequestParams` (object)
  - `definition` (string, required): The rule definition IaC example: `definition:\n cond_type: attribute\n resource_types:\n - aws_s3_bucket_public_access_block\n attribute: block_public_acls\n operator: equals\n value: false` Secrets example: `definition:\n cond_type: secrets\n value: AIza[0-9A-Za-z-_]{35}`
  - `definitionLink` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`, required)
  - `remediationDescription` (string): The remediation steps that will appear on the Appsec rule's findings. IaC Example: Set block_public_acls to true in aws_s3_bucket_public_access_block resource Secrets Example: Revoke the GCP API key immediately through the Google Cloud Console.
- `Frameworks` (object): Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - `frameworkDetails` ()
    - allOf:
      - `FrameworkDetails`
- `Scanner` (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
  - (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
- `Severity` (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule
  - (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule

## Get an AppSec rule

[only XSIAM]

> Get the details of the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the details of the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get the details of the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**GET** `/public_api/appsec/v1/rules/{ruleId}` (GetRuleById)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `ruleId` (string, required): Unique identifier of the Application Security rule
Responses:
- 200: Ok
  - `DetectionRule`

Schemas:
- `DetectionRule` (object): Details of the Application Security rule
  - Details of the Application Security rule
  - `category` (string): Custom Appsec rule category.
  - `cloudProvider` (`CloudProvider`)
  - `complianceStandards` (`ComplianceStandard`)
  - `createdAt` (string date-time): The timestamp when the AppSec rule was created.
  - `cspmRuleId` (string): The ID of the mapped Cloud Security rule. When set, findings from this AppSec rule are correlated with the corresponding Cloud Security rule. Returns `null` if no rule is mapped.
  - `cspmTypeId` (number): The numeric type identifier of the mapped Cloud Security rule. Returned only when the AppSec rule is linked to a rule via `cspmRuleId`.
  - `description` (string): The rule description.
  - `detectionMethod` (string): Security scanner used to detect findings for this rule.
  - `docLink` (string): A URL linking to the relevant Cortex documentation page.
  - `domain` (string): The domain associated with the rule.
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string)
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `findingTypeName` (string): Display name of the finding type associated with this rule. Matches the rule `name` for custom rules.
  - `frameworks` (array of `Frameworks`)
  - `id` (string): Unique identifier of the AppSec rule.
  - `isCustom` (boolean): Indicates whether the rule is a custom rule created by the user (true) or an out-of-the-box rule (false).
  - `isEnabled` (boolean): Indicates whether the rule is currently active and will generate findings during scans.
  - `labels` (array of string): Labels assigned to the rule.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactic identifiers associated with this rule. Returns an empty array if no tactics are mapped.
  - `mitreTechniques` (array of string): The MITRE ATT&CK technique identifiers associated with this rule. Returns an empty array if no techniques are mapped.
  - `name` (string): Name of the Appsec rule.
  - `owner` (string): The internal service owner of the rule.
  - `scanner` (`Scanner`)
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief summary of the rule. If not provided, this field is null.
  - `subCategory` (string): Custom rule subcategory.
  - `updatedAt` (string date-time): The timestamp when the AppSec rule was last modified.
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
- `ComplianceStandard` (object): An array of compliance standards associated with this rule.
  - An array of compliance standards associated with this rule.
  - `controls` (array of `Control`)
  - `standardName` (string): The name of the compliance framework or standard that this rule is mapped to.
- `Control` (object): An array of individual controls within the compliance standard that this rule satisfies.
  - An array of individual controls within the compliance standard that this rule satisfies.
  - `controlDefinition` (string, required): A description of what the compliance control requires or validates.
  - `controlName` (string, required): The name or identifier of the compliance control.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
  - (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
- `FrameworkDetails` (object)
  - `definition` (string): The rule definition.
  - `definition_link` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`)
  - `remediation_description` (string): The remediation steps that will appear on the Appsec rule's findings.
  - `remediation_ids` (array of string): The IDs of related remediation resources.
  - `resource_types` (array of string): The resource types associated with the rule.
- `FrameworkName` (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
  - (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
- `Frameworks` (object): Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - `frameworkDetails` ()
    - allOf:
      - `FrameworkDetails`
- `Scanner` (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
  - (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
- `Severity` (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule
  - (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule

## Delete an AppSec rule

[only XSIAM]

> Delete the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Delete the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Delete the specified Application Security rule.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**DELETE** `/public_api/appsec/v1/rules/{ruleId}` (DeleteRuleById)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `ruleId` (string, required): Unique identifier of the Application Security rule
Responses:
- 200: Ok
  - `message` (string, required)

## Update an AppSec rule

[only XSIAM]

> Update an existing Application Security rule. If it's an out-of-the-box rule, the only modification you can make is to add labels. For custom rules, you can modify all of the fields.\
> \
> \*\*Note:\*\* To customize an out-of-the-box rule, you can create a custom rule by cloning the existing one. This allows you to make changes to the original rule according to your requirements.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update an existing Application Security rule. If it's an out-of-the-box rule, the only modification you can make is to add labels. For custom rules, you can modify all of the fields.\
> \
> \*\*Note:\*\* To customize an out-of-the-box rule, you can create a custom rule by cloning the existing one. This allows you to make changes to the original rule according to your requirements.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Update an existing Application Security rule. If it's an out-of-the-box rule, the only modification you can make is to add labels. For custom rules, you can modify all of the fields.\
> \
> \*\*Note:\*\* To customize an out-of-the-box rule, you can create a custom rule by cloning the existing one. This allows you to make changes to the original rule according to your requirements.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**PATCH** `/public_api/appsec/v1/rules/{ruleId}` (ModifyRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `ruleId` (string, required): Unique identifier of the Application Security rule
Request body (application/json, required):
- anyOf:
  - `CreateOrModifyCustomRuleRequestParams`
  - `ModifyRuleParams`
Responses:
- 200: Ok
  - `ModifyRuleResponseObject`

Schemas:
- `CreateOrModifyCustomRuleRequestParams` (object): Define the Application Security custom rule. The `category` option should match your selection for `scanner`.
  - Define the Application Security custom rule. The `category` option should match your selection for `scanner`.
  - `category` (required)
    - anyOf:
      - `CustomRuleIacCategory`
      - `CustomRuleSecretsCategory`
  - `clonedFromRuleId` (string): Optional. ID of the source rule from which this rule was cloned. This field is present only for cloned rules.
  - `cspmRuleId` (string): The unique identifier of the Cloud Security rule to which the custom Application Security rule will be mapped. Applicable only when `scanner` is set to `IAC`.
  - `description` (string): Description of the rule
  - `frameworks` (`FrameworkRequestParams`, required)
  - `labels` (array of string): Labels to be assigned to the rule
  - `name` (string, required): A unique name for the Appsec rule.
  - `scanner` (`CustomRuleScanner`, required)
  - `severity` (`Severity`, required)
  - `subCategory` (`CustomRuleIacSubCategory`, required)
- `ModifyRuleParams` (object)
  - `labels` (array of string, required): List of rule labels
- `ModifyRuleResponseObject` (object): Updated details of the modified Application Security rule
  - Updated details of the modified Application Security rule
  - `rule` (`DetectionRule`)
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, IBM, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
- `ComplianceStandard` (object): An array of compliance standards associated with this rule.
  - An array of compliance standards associated with this rule.
  - `controls` (array of `Control`)
  - `standardName` (string): The name of the compliance framework or standard that this rule is mapped to.
- `Control` (object): An array of individual controls within the compliance standard that this rule satisfies.
  - An array of individual controls within the compliance standard that this rule satisfies.
  - `controlDefinition` (string, required): A description of what the compliance control requires or validates.
  - `controlName` (string, required): The name or identifier of the compliance control.
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): Custom rule IaC category. Applicable only when `scanner` is set to `IAC`.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): Custom rule IaC category. Applicable only when `scanner` is set to `IAC`.
- `CustomRuleIacSubCategory` (string, enum: GUARDRAILS, RISKY_MODELS, PUBLIC_EXPOSURE, PERMISSIONS, ENCRYPTION, RETENTION, FORMATS, DISABLED_OR_MISSING, UNDER_USE, NETWORK_POLICIES, ACCESS_CONTROL, LOGGING_AND_MONITORING, RESOURCE_MANAGEMENT, NATIVE_SECURITY_CONTROLS, MANAGEMENT_SERVICES_EXPOSURE, OVERPROVISIONED, STARTUP_SCRIPT_LEAKS, DEFAULT_CREDENTIALS_OR_AUTH, UNSANCTIONED_RESOURCE_OR_TYPE, BACKUPS, VERSIONING, REPLICATION, ALERTING, REDUNDANCY, ADMIN_INTERFACES, DATABASE_ENDPOINTS, STORAGE_BUCKETS, APIS, SENSITIVE_PORTS, LOAD_BALANCING, INGRESS_CONTROLS, EGRESS_CONTROLS, ENCRYPTION_AND_PROTOCOLS, VPC_VCN_VNET, FLOW_LOGS, TAGS_AND_METADATA, RESOURCE_HEALTH, PERFORMANCE_MONITORING, ALERTING_AND_NOTIFICATIONS, UNINTEGRATED, STORAGE, OVERLY_PERMISSIVE, UNUSED, CREDENTIAL_EXPOSURE, MFA, ROLE_SEPARATION, SHARED, EXPIRED_KEY_CONTROLS, AUTHENTICATION_POLICIES): Custom rule subcategory. The supported values depend on the selected category. Refer to the following table for the valid subcategories for each category. Note: This field is applicable only when `scanner` is set to `IAC`. ## Category and Subcategory Table for IaC Scanner | Category | Subcategory | |----------|-------------| | AI and Machine Learning (`AI_ML`) | Guardrails (`GUARDRAILS`) | | AI and Machine Learning (`AI_ML`) | Risky models (`RISKY_MODELS`) | | AI and Machine Learning (`AI_ML`) | Public Exposure (`PUBLIC_EXPOSURE`) | | AI and Machine Learning (`AI_ML`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Encryption (`ENCRYPTION`) | | Logging (`LOGGING`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Retention (`RETENTION`) | | Logging (`LOGGING`) | Formats (`FORMATS`) | | Logging (`LOGGING`) | Disabled or missing (`DISABLED_OR_MISSING`) | | Logging (`LOGGING`) | Public Exposure (`PUBLIC_EXPOSURE`) | | Logging (`LOGGING`) | Under Use (`UNDER_USE`) | | Kubernetes (`KUBERNETES`) | Network Policies (`NETWORK_POLICIES`) | | Kubernetes (`KUBERNETES`) | Access Control (`ACCESS_CONTROL`) | | Kubernetes (`KUBERNETES`) | Logging and Monitoring (`LOGGING_AND_MONITORING`) | | Kubernetes (`KUBERNETES`) | Resource Management (`RESOURCE_MANAGEMENT`) | | Kubernetes (`KUBERNETES`) | Native Security Controls (`NATIVE_SECURITY_CONTROLS`) | | Kubernetes (`KUBERNETES`) | Management Services Exposure (`MANAGEMENT_SERVICES_EXPOSURE`) | | Compute (`COMPUTE`) | Overprovisioned (`OVERPROVISIONED`) | | Compute (`COMPUTE`) | Startup Script Leaks (`STARTUP_SCRIPT_LEAKS`) | | Compute (`COMPUTE`) | Default Credentials or Auth (`DEFAULT_CREDENTIALS_OR_AUTH`) | | Compute (`COMPUTE`) | Unsanctioned Resource or Type (`UNSANCTIONED_RESOURCE_OR_TYPE`) | | Storage (`STORAGE`) | Encryption (`ENCRYPTION`) | | Storage (`STORAGE`) | Permissions (`PERMISSIONS`) | | Storage (`STORAGE`) | Backups (`BACKUPS`) | | Storage (`STORAGE`) | Versioning (`VERSIONING`) | | Storage (`STORAGE`) | Replication (`REPLICATION`) | | Storage (`STORAGE`) | Alerting (`ALERTING`) | | Storage (`STORAGE`) | Redundancy (`REDUNDANCY`) | | Public (`PUBLIC`) | Admin Interfaces (`ADMIN_INTERFACES`) | | Public (`PUBLIC`) | Database Endpoints (`DATABASE_ENDPOINTS`) | | Public (`PUBLIC`) | Storage Buckets (`STORAGE_BUCKETS`) | | Public (`PUBLIC`) | APIs (`APIS`) | | Public (`PUBLIC`) | Sensitive Ports (`SENSITIVE_PORTS`) | | Networking (`NETWORKING`) | Load Balancing (`LOAD_BALANCING`) | | Networking (`NETWORKING`) | Ingress Controls (`INGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Egress Controls (`EGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Encryption and Protocols (`ENCRYPTION_AND_PROTOCOLS`) | | Networking (`NETWORKING`) | VPC/VCN/VNET (`VPC_VCN_VNET`) | | Networking (`NETWORKING`) | Flow Logs (`FLOW_LOGS`) | | Monitoring (`MONITORING`) | Tags and metadata (`TAGS_AND_METADATA`) | | Monitoring (`MONITORING`) | Resource Health (`RESOURCE_HEALTH`) | | Monitoring (`MONITORING`) | Performance Monitoring (`PERFORMANCE_MONITORING`) | | Monitoring (`MONITORING`) | Alerting and Notifications (`ALERTING_AND_NOTIFICATIONS`) | | Monitoring (`MONITORING`) | Unintegrated (`UNINTEGRATED`) | | Monitoring (`MONITORING`) | Storage (`STORAGE`) | | IAM (`IAM`) | Overly Permissive (`OVERLY_PERMISSIVE`) | | IAM (`IAM`) | Unused (`UNUSED`) | | IAM (`IAM`) | Credential Exposure (`CREDENTIAL_EXPOSURE`) | | IAM (`IAM`) | MFA (`MFA`) | | IAM (`IAM`) | Role Separation (`ROLE_SEPARATION`) | | IAM (`IAM`) | Shared (`SHARED`) | | IAM (`IAM`) | Expired Key Controls (`EXPIRED_KEY_CONTROLS`) | | IAM (`IAM`) | Authentication Policies (`AUTHENTICATION_POLICIES`) |
  - (string, enum: GUARDRAILS, RISKY_MODELS, PUBLIC_EXPOSURE, PERMISSIONS, ENCRYPTION, RETENTION, FORMATS, DISABLED_OR_MISSING, UNDER_USE, NETWORK_POLICIES, ACCESS_CONTROL, LOGGING_AND_MONITORING, RESOURCE_MANAGEMENT, NATIVE_SECURITY_CONTROLS, MANAGEMENT_SERVICES_EXPOSURE, OVERPROVISIONED, STARTUP_SCRIPT_LEAKS, DEFAULT_CREDENTIALS_OR_AUTH, UNSANCTIONED_RESOURCE_OR_TYPE, BACKUPS, VERSIONING, REPLICATION, ALERTING, REDUNDANCY, ADMIN_INTERFACES, DATABASE_ENDPOINTS, STORAGE_BUCKETS, APIS, SENSITIVE_PORTS, LOAD_BALANCING, INGRESS_CONTROLS, EGRESS_CONTROLS, ENCRYPTION_AND_PROTOCOLS, VPC_VCN_VNET, FLOW_LOGS, TAGS_AND_METADATA, RESOURCE_HEALTH, PERFORMANCE_MONITORING, ALERTING_AND_NOTIFICATIONS, UNINTEGRATED, STORAGE, OVERLY_PERMISSIVE, UNUSED, CREDENTIAL_EXPOSURE, MFA, ROLE_SEPARATION, SHARED, EXPIRED_KEY_CONTROLS, AUTHENTICATION_POLICIES): Custom rule subcategory. The supported values depend on the selected category. Refer to the following table for the valid subcategories for each category. Note: This field is applicable only when `scanner` is set to `IAC`. ## Category and Subcategory Table for IaC Scanner | Category | Subcategory | |----------|-------------| | AI and Machine Learning (`AI_ML`) | Guardrails (`GUARDRAILS`) | | AI and Machine Learning (`AI_ML`) | Risky models (`RISKY_MODELS`) | | AI and Machine Learning (`AI_ML`) | Public Exposure (`PUBLIC_EXPOSURE`) | | AI and Machine Learning (`AI_ML`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Encryption (`ENCRYPTION`) | | Logging (`LOGGING`) | Permissions (`PERMISSIONS`) | | Logging (`LOGGING`) | Retention (`RETENTION`) | | Logging (`LOGGING`) | Formats (`FORMATS`) | | Logging (`LOGGING`) | Disabled or missing (`DISABLED_OR_MISSING`) | | Logging (`LOGGING`) | Public Exposure (`PUBLIC_EXPOSURE`) | | Logging (`LOGGING`) | Under Use (`UNDER_USE`) | | Kubernetes (`KUBERNETES`) | Network Policies (`NETWORK_POLICIES`) | | Kubernetes (`KUBERNETES`) | Access Control (`ACCESS_CONTROL`) | | Kubernetes (`KUBERNETES`) | Logging and Monitoring (`LOGGING_AND_MONITORING`) | | Kubernetes (`KUBERNETES`) | Resource Management (`RESOURCE_MANAGEMENT`) | | Kubernetes (`KUBERNETES`) | Native Security Controls (`NATIVE_SECURITY_CONTROLS`) | | Kubernetes (`KUBERNETES`) | Management Services Exposure (`MANAGEMENT_SERVICES_EXPOSURE`) | | Compute (`COMPUTE`) | Overprovisioned (`OVERPROVISIONED`) | | Compute (`COMPUTE`) | Startup Script Leaks (`STARTUP_SCRIPT_LEAKS`) | | Compute (`COMPUTE`) | Default Credentials or Auth (`DEFAULT_CREDENTIALS_OR_AUTH`) | | Compute (`COMPUTE`) | Unsanctioned Resource or Type (`UNSANCTIONED_RESOURCE_OR_TYPE`) | | Storage (`STORAGE`) | Encryption (`ENCRYPTION`) | | Storage (`STORAGE`) | Permissions (`PERMISSIONS`) | | Storage (`STORAGE`) | Backups (`BACKUPS`) | | Storage (`STORAGE`) | Versioning (`VERSIONING`) | | Storage (`STORAGE`) | Replication (`REPLICATION`) | | Storage (`STORAGE`) | Alerting (`ALERTING`) | | Storage (`STORAGE`) | Redundancy (`REDUNDANCY`) | | Public (`PUBLIC`) | Admin Interfaces (`ADMIN_INTERFACES`) | | Public (`PUBLIC`) | Database Endpoints (`DATABASE_ENDPOINTS`) | | Public (`PUBLIC`) | Storage Buckets (`STORAGE_BUCKETS`) | | Public (`PUBLIC`) | APIs (`APIS`) | | Public (`PUBLIC`) | Sensitive Ports (`SENSITIVE_PORTS`) | | Networking (`NETWORKING`) | Load Balancing (`LOAD_BALANCING`) | | Networking (`NETWORKING`) | Ingress Controls (`INGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Egress Controls (`EGRESS_CONTROLS`) | | Networking (`NETWORKING`) | Encryption and Protocols (`ENCRYPTION_AND_PROTOCOLS`) | | Networking (`NETWORKING`) | VPC/VCN/VNET (`VPC_VCN_VNET`) | | Networking (`NETWORKING`) | Flow Logs (`FLOW_LOGS`) | | Monitoring (`MONITORING`) | Tags and metadata (`TAGS_AND_METADATA`) | | Monitoring (`MONITORING`) | Resource Health (`RESOURCE_HEALTH`) | | Monitoring (`MONITORING`) | Performance Monitoring (`PERFORMANCE_MONITORING`) | | Monitoring (`MONITORING`) | Alerting and Notifications (`ALERTING_AND_NOTIFICATIONS`) | | Monitoring (`MONITORING`) | Unintegrated (`UNINTEGRATED`) | | Monitoring (`MONITORING`) | Storage (`STORAGE`) | | IAM (`IAM`) | Overly Permissive (`OVERLY_PERMISSIVE`) | | IAM (`IAM`) | Unused (`UNUSED`) | | IAM (`IAM`) | Credential Exposure (`CREDENTIAL_EXPOSURE`) | | IAM (`IAM`) | MFA (`MFA`) | | IAM (`IAM`) | Role Separation (`ROLE_SEPARATION`) | | IAM (`IAM`) | Shared (`SHARED`) | | IAM (`IAM`) | Expired Key Controls (`EXPIRED_KEY_CONTROLS`) | | IAM (`IAM`) | Authentication Policies (`AUTHENTICATION_POLICIES`) |
- `CustomRuleScanner` (string, enum: IAC, SECRETS): The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
  - (string, enum: IAC, SECRETS): The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): Custom rule secret category. Applicable only when `scanner` is set to `SECRETS`.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): Custom rule secret category. Applicable only when `scanner` is set to `SECRETS`.
- `DetectionRule` (object): Details of the Application Security rule
  - Details of the Application Security rule
  - `category` (string): Custom Appsec rule category.
  - `cloudProvider` (`CloudProvider`)
  - `complianceStandards` (`ComplianceStandard`)
  - `createdAt` (string date-time): The timestamp when the AppSec rule was created.
  - `cspmRuleId` (string): The ID of the mapped Cloud Security rule. When set, findings from this AppSec rule are correlated with the corresponding Cloud Security rule. Returns `null` if no rule is mapped.
  - `cspmTypeId` (number): The numeric type identifier of the mapped Cloud Security rule. Returned only when the AppSec rule is linked to a rule via `cspmRuleId`.
  - `description` (string): The rule description.
  - `detectionMethod` (string): Security scanner used to detect findings for this rule.
  - `docLink` (string): A URL linking to the relevant Cortex documentation page.
  - `domain` (string): The domain associated with the rule.
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string)
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `findingTypeName` (string): Display name of the finding type associated with this rule. Matches the rule `name` for custom rules.
  - `frameworks` (array of `Frameworks`)
  - `id` (string): Unique identifier of the AppSec rule.
  - `isCustom` (boolean): Indicates whether the rule is a custom rule created by the user (true) or an out-of-the-box rule (false).
  - `isEnabled` (boolean): Indicates whether the rule is currently active and will generate findings during scans.
  - `labels` (array of string): Labels assigned to the rule.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactic identifiers associated with this rule. Returns an empty array if no tactics are mapped.
  - `mitreTechniques` (array of string): The MITRE ATT&CK technique identifiers associated with this rule. Returns an empty array if no techniques are mapped.
  - `name` (string): Name of the Appsec rule.
  - `owner` (string): The internal service owner of the rule.
  - `scanner` (`Scanner`)
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief summary of the rule. If not provided, this field is null.
  - `subCategory` (string): Custom rule subcategory.
  - `updatedAt` (string date-time): The timestamp when the AppSec rule was last modified.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
  - (string, enum: Code, Configuration, Data, Vulnerability): Category of findings this rule generates.
- `FrameworkDetails` (object)
  - `definition` (string): The rule definition.
  - `definition_link` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`)
  - `remediation_description` (string): The remediation steps that will appear on the Appsec rule's findings.
  - `remediation_ids` (array of string): The IDs of related remediation resources.
  - `resource_types` (array of string): The resource types associated with the rule.
- `FrameworkName` (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
  - (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
- `FrameworkRequestParams` (object)
  - `definition` (string, required): The rule definition IaC example: `definition:\n cond_type: attribute\n resource_types:\n - aws_s3_bucket_public_access_block\n attribute: block_public_acls\n operator: equals\n value: false` Secrets example: `definition:\n cond_type: secrets\n value: AIza[0-9A-Za-z-_]{35}`
  - `definitionLink` (string): **http** link to the definition documentation.
  - `name` (`FrameworkName`, required)
  - `remediationDescription` (string): The remediation steps that will appear on the Appsec rule's findings. IaC Example: Set block_public_acls to true in aws_s3_bucket_public_access_block resource Secrets Example: Revoke the GCP API key immediately through the Google Cloud Console.
- `Frameworks` (object): Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework.
  - `frameworkDetails` ()
    - allOf:
      - `FrameworkDetails`
- `Scanner` (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
  - (string, enum: CICD, IAC, SCA, SECRETS): The scanner type used by this rule to detect security issues.
- `Severity` (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule
  - (string, enum: CRITICAL, HIGH, LOW, MEDIUM): Severity level of the rule

## Get AppSec rule labels

[only XSIAM]

> Get a list of all of the Application Security rule labels.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get a list of all of the Application Security rule labels.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get a list of all of the Application Security rule labels.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**GET** `/public_api/appsec/v1/rules/rule-labels` (GetLabels)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `GetLabelsResponse`

Schemas:
- `GetLabelsResponse` (object): A list of labels
  - A list of labels
  - `labels` (array of string)

## Create an AppSec rule validation

[only XSIAM]

> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Rules`

**POST** `/public_api/appsec/v1/rules/validate` (ValidateCustomRule)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- (array of `ValidateCustomRuleRequestParams`)
Responses:
- 200: Ok
  - `ValidateCodeResponse`

Schemas:
- `ValidateCustomRuleRequestParams` (object)
  - `definition` (string, required)
  - `framework` (`FrameworkName`, required)
- `ValidateCodeResponse` (object)
  - anyOf:
    - `frameworksErrors` (array of `FrameworkErrorsResponseData`)
    - `isValid` (boolean)
  - (object)
- `FrameworkErrorsResponseData` (object)
  - `errors` (array of string)
  - `framework` (`FrameworkName`)
- `FrameworkName` (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
  - (string, enum: ARM, BICEP, CLOUDFORMATION, KUBERNETES, TERRAFORM): Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
