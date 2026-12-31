# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/unified-rules/models, xdr-api/unified-rules/models, cortex-cloud-api/unified-rules/models

## The Severity object

Schemas:
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The CloudProvider object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.

## The Category object

Schemas:
- `Category` (string, enum: AI_ML, API_KEYS, API_SECURITY, ACCESS_AUTH, ARTIFACT_INTEGRITY_VALIDATION, BUFFER, SUPPLY_CHAIN, CLOUD_SERVICE_PROVIDER_KEYS, COMPUTE, CONFIGURATION_DEPLOYMENT, CREDENTIAL_HYGIENE, CREDENTIALS_MGMT, CRYPTOGRAPHIC, DATA_EXPOSURE, DATA_PROTECTION, DATABASE_CREDENTIALS, DEPENDENCY_CHAINS, DESERIALIZATION, DRIFT, ENCRYPTION, ENCRYPTION_KEYS, ENVIRONMENT_VARIABLES, FLOW_CONTROL_MECHANISM, GENERAL, IAM, IDENTIFY_ACCESS_MANAGEMENT, IDENTITY_ACCESS_MANAGEMENT, INJECTION, INPUT_VALIDATION, KUBERNETES, LICENSES, LOGGING, LOGGING_AND_VISIBILITY, MONITORING, NETWORK_RISKS, NETWORKING, NON_PERMISSIVE, OTHER_SAST, PIPELINE_BASED_ACCESS_CONTROLS, PIPELINE_CONFIGURATION, PIPELINE_FLOW_CONTROL, POLICY3D, PPE, PUBLIC, PUBLIC_EXPOSURE, RESOURCE_MGMT, SCM_SYSTEM_CONFIGURATION, SSH_KEYS, SAST, SCA, SECRETS, SECURE_CODING, SENSITIVE_TOKENS, SESSION_MGMT, STORAGE, STRONG_COPYLEFT, SUPPLY CHAIN, SYSTEM_CONFIGURATION, THIRD_PARTY_SERVICES, TOOLS_OPERATIONAL_RISKS, VULNERABILITIES, WEAK_COPYLEFT): The security category of an AppSec rule. Categories classify the type of security issue the rule detects.
  - (string, enum: AI_ML, API_KEYS, API_SECURITY, ACCESS_AUTH, ARTIFACT_INTEGRITY_VALIDATION, BUFFER, SUPPLY_CHAIN, CLOUD_SERVICE_PROVIDER_KEYS, COMPUTE, CONFIGURATION_DEPLOYMENT, CREDENTIAL_HYGIENE, CREDENTIALS_MGMT, CRYPTOGRAPHIC, DATA_EXPOSURE, DATA_PROTECTION, DATABASE_CREDENTIALS, DEPENDENCY_CHAINS, DESERIALIZATION, DRIFT, ENCRYPTION, ENCRYPTION_KEYS, ENVIRONMENT_VARIABLES, FLOW_CONTROL_MECHANISM, GENERAL, IAM, IDENTIFY_ACCESS_MANAGEMENT, IDENTITY_ACCESS_MANAGEMENT, INJECTION, INPUT_VALIDATION, KUBERNETES, LICENSES, LOGGING, LOGGING_AND_VISIBILITY, MONITORING, NETWORK_RISKS, NETWORKING, NON_PERMISSIVE, OTHER_SAST, PIPELINE_BASED_ACCESS_CONTROLS, PIPELINE_CONFIGURATION, PIPELINE_FLOW_CONTROL, POLICY3D, PPE, PUBLIC, PUBLIC_EXPOSURE, RESOURCE_MGMT, SCM_SYSTEM_CONFIGURATION, SSH_KEYS, SAST, SCA, SECRETS, SECURE_CODING, SENSITIVE_TOKENS, SESSION_MGMT, STORAGE, STRONG_COPYLEFT, SUPPLY CHAIN, SYSTEM_CONFIGURATION, THIRD_PARTY_SERVICES, TOOLS_OPERATIONAL_RISKS, VULNERABILITIES, WEAK_COPYLEFT): The security category of an AppSec rule. Categories classify the type of security issue the rule detects.

## The Scanner object

Schemas:
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.

## The CustomRuleScanner object

Schemas:
- `CustomRuleScanner` (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.

## The FrameworkName object

Schemas:
- `FrameworkName` (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
  - (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.

## The FindingCategory object

Schemas:
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.

## The LocationInDeliveryChain object

Schemas:
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.

## The CustomRuleIacCategory object

Schemas:
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.

## The CustomRuleSecretsCategory object

Schemas:
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.

## The CustomRuleCategory object

Schemas:
- `CustomRuleCategory` (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
  - anyOf:
    - `CustomRuleIacCategory`
    - `CustomRuleSecretsCategory`
  - (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.

## The CustomRuleIacSubCategory object

Schemas:
- `CustomRuleIacSubCategory` (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
  - (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.

## The Record\_string.unknown\_ object

Schemas:
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The Control object

Schemas:
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.

## The ComplianceStandard object

Schemas:
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.

## The RuleFramework object

Schemas:
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).

## The FrameworkRequestParams object

Schemas:
- `FrameworkName` (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
  - (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
- `FrameworkRequestParams` (object): The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - `definition` (string): The YAML rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to an external definition for this framework rule.
  - `name` (required): The IaC framework or language this definition applies to.
    - allOf:
      - `FrameworkName`
    - (): The IaC framework or language this definition applies to.
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.

## The CspmQuery object

Schemas:
- `CspmQuery` (object): The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - (any key: )
  - The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - `json` (): The query expressed as a structured JSON object.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object.
  - `prisma_json` (): The query expressed as a structured JSON object in Prisma Cloud format.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object in Prisma Cloud format.
  - `rql` (string): The RQL (Resource Query Language) query string used to evaluate cloud resources in Prisma Cloud (for example, `config where cloud.type = 'aws' AND api.name = 'aws-s3api-get-bucket-encryption'`).
  - `type` (string): The query type that determines how the query is evaluated (for example, `Config`, `Network`, `Event`).
  - `xql` (string): The XQL (Cortex Query Language) query string used to evaluate cloud resources.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The CspmRule object

Schemas:
- `CspmRule` (object): Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `complianceMetadata` (array of `Record_string.unknown_`): Compliance framework metadata associated with this rule, such as control IDs and standard names.
  - `deleted` (boolean): Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
  - `id` (string): Unique identifier of the CSPM rule.
  - `labels` (array of string): User-defined labels assigned to the CSPM rule for organization and filtering.
  - `lastModifiedBy` (string): The username or identifier of the user who last modified this CSPM rule.
  - `metadata` (): Additional key-value metadata associated with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata associated with the CSPM rule.
  - `name` (string): Human-readable display name of the CSPM rule.
  - `owner` (string): The team or system that owns and maintains this CSPM rule.
  - `providers` (array of string): The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
  - `query` (): The query definition used by the CSPM rule to evaluate cloud resources.
    - allOf:
      - `Record_string.unknown_`
    - (): The query definition used by the CSPM rule to evaluate cloud resources.
  - `severity` (string): The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
  - `type` (string): The type classification of the CSPM rule (for example, `Config` or `Network`).
  - `version` (string): The version identifier of the CSPM rule definition.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The PublicDetectionRule object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
- `PublicDetectionRule` (object): Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - `category` (string): The security category of the rule.
  - `clonedFrom` (string): The name of the original rule that this rule was cloned from, if applicable.
  - `clonedFromRuleId` (string): The unique identifier of the original rule that this rule was cloned from, if applicable.
  - `cloudProvider` (): The cloud provider associated with this rule.
    - allOf:
      - `CloudProvider`
    - (): The cloud provider associated with this rule.
  - `complianceStandards` (array of `ComplianceStandard`): The compliance standards and controls that this rule maps to.
  - `createdAt` (string date-time): The date and time when the rule was created, in ISO 8601 format.
  - `cspmRuleId` (string): The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
  - `cspmTypeId` (number double): The numeric type identifier of the linked CSPM rule.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `detectionMethod` (string): The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
  - `docLink` (string): Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
  - `domain` (string): The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string): A URL or reference to documentation describing the finding type and remediation guidance.
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `frameworks` (array of `RuleFramework`): The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
  - `id` (string): Unique identifier of the AppSec detection rule.
  - `isCustom` (boolean): Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
  - `isEnabled` (boolean): Indicates whether the rule is currently active. When `true`, the rule is enabled.
  - `labels` (array of string): User-defined labels assigned to the rule for organization and filtering.
  - `locationInDeliveryChain` (): The SDLC stage where this rule applies.
    - allOf:
      - `LocationInDeliveryChain`
    - (): The SDLC stage where this rule applies.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactics associated with the threat this rule detects.
  - `mitreTechniques` (array of string): The MITRE ATT&CK techniques associated with the threat this rule detects.
  - `name` (string): Name of the AppSec rule.
  - `owner` (string): The team or system that owns and maintains this rule.
  - `scanner` (`Scanner`)
  - `scannerRuleId` (string): The unique identifier of the rule within the scanner system.
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief one-line summary of what the rule detects.
  - `subCategory` (string): The subcategory that further classifies the type of security issue within the rule's category.
  - `updatedAt` (string date-time): The date and time when the rule was last updated, in ISO 8601 format.
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The PublicUnifiedRuleResponse object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.
- `CspmRule` (object): Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `complianceMetadata` (array of `Record_string.unknown_`): Compliance framework metadata associated with this rule, such as control IDs and standard names.
  - `deleted` (boolean): Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
  - `id` (string): Unique identifier of the CSPM rule.
  - `labels` (array of string): User-defined labels assigned to the CSPM rule for organization and filtering.
  - `lastModifiedBy` (string): The username or identifier of the user who last modified this CSPM rule.
  - `metadata` (): Additional key-value metadata associated with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata associated with the CSPM rule.
  - `name` (string): Human-readable display name of the CSPM rule.
  - `owner` (string): The team or system that owns and maintains this CSPM rule.
  - `providers` (array of string): The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
  - `query` (): The query definition used by the CSPM rule to evaluate cloud resources.
    - allOf:
      - `Record_string.unknown_`
    - (): The query definition used by the CSPM rule to evaluate cloud resources.
  - `severity` (string): The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
  - `type` (string): The type classification of the CSPM rule (for example, `Config` or `Network`).
  - `version` (string): The version identifier of the CSPM rule definition.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
- `PublicDetectionRule` (object): Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - `category` (string): The security category of the rule.
  - `clonedFrom` (string): The name of the original rule that this rule was cloned from, if applicable.
  - `clonedFromRuleId` (string): The unique identifier of the original rule that this rule was cloned from, if applicable.
  - `cloudProvider` (): The cloud provider associated with this rule.
    - allOf:
      - `CloudProvider`
    - (): The cloud provider associated with this rule.
  - `complianceStandards` (array of `ComplianceStandard`): The compliance standards and controls that this rule maps to.
  - `createdAt` (string date-time): The date and time when the rule was created, in ISO 8601 format.
  - `cspmRuleId` (string): The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
  - `cspmTypeId` (number double): The numeric type identifier of the linked CSPM rule.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `detectionMethod` (string): The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
  - `docLink` (string): Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
  - `domain` (string): The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string): A URL or reference to documentation describing the finding type and remediation guidance.
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `frameworks` (array of `RuleFramework`): The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
  - `id` (string): Unique identifier of the AppSec detection rule.
  - `isCustom` (boolean): Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
  - `isEnabled` (boolean): Indicates whether the rule is currently active. When `true`, the rule is enabled.
  - `labels` (array of string): User-defined labels assigned to the rule for organization and filtering.
  - `locationInDeliveryChain` (): The SDLC stage where this rule applies.
    - allOf:
      - `LocationInDeliveryChain`
    - (): The SDLC stage where this rule applies.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactics associated with the threat this rule detects.
  - `mitreTechniques` (array of string): The MITRE ATT&CK techniques associated with the threat this rule detects.
  - `name` (string): Name of the AppSec rule.
  - `owner` (string): The team or system that owns and maintains this rule.
  - `scanner` (`Scanner`)
  - `scannerRuleId` (string): The unique identifier of the rule within the scanner system.
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief one-line summary of what the rule detects.
  - `subCategory` (string): The subcategory that further classifies the type of security issue within the rule's category.
  - `updatedAt` (string date-time): The date and time when the rule was last updated, in ISO 8601 format.
- `PublicUnifiedRuleResponse` (object): Represents a unified rule pair containing both the linked AppSec and CSPM rule objects.
  - Represents a unified rule pair containing both the linked AppSec and CSPM rule objects.
  - `appsec` (`PublicDetectionRule`)
  - `cspm` (`CspmRule`)
  - `id` (string): The primary identifier of the unified rule pair. This is always the **AppSec rule ID**. Use this value for all subsequent GET, PUT, and DELETE operations on this unified rule.
  - `warnings` (array of string): A list of non-fatal warning messages generated during the operation (for example, partial data availability from a downstream service).
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The PublicUnifiedRuleListResponse object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.
- `CspmRule` (object): Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `complianceMetadata` (array of `Record_string.unknown_`): Compliance framework metadata associated with this rule, such as control IDs and standard names.
  - `deleted` (boolean): Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
  - `id` (string): Unique identifier of the CSPM rule.
  - `labels` (array of string): User-defined labels assigned to the CSPM rule for organization and filtering.
  - `lastModifiedBy` (string): The username or identifier of the user who last modified this CSPM rule.
  - `metadata` (): Additional key-value metadata associated with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata associated with the CSPM rule.
  - `name` (string): Human-readable display name of the CSPM rule.
  - `owner` (string): The team or system that owns and maintains this CSPM rule.
  - `providers` (array of string): The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
  - `query` (): The query definition used by the CSPM rule to evaluate cloud resources.
    - allOf:
      - `Record_string.unknown_`
    - (): The query definition used by the CSPM rule to evaluate cloud resources.
  - `severity` (string): The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
  - `type` (string): The type classification of the CSPM rule (for example, `Config` or `Network`).
  - `version` (string): The version identifier of the CSPM rule definition.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
- `PublicDetectionRule` (object): Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - `category` (string): The security category of the rule.
  - `clonedFrom` (string): The name of the original rule that this rule was cloned from, if applicable.
  - `clonedFromRuleId` (string): The unique identifier of the original rule that this rule was cloned from, if applicable.
  - `cloudProvider` (): The cloud provider associated with this rule.
    - allOf:
      - `CloudProvider`
    - (): The cloud provider associated with this rule.
  - `complianceStandards` (array of `ComplianceStandard`): The compliance standards and controls that this rule maps to.
  - `createdAt` (string date-time): The date and time when the rule was created, in ISO 8601 format.
  - `cspmRuleId` (string): The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
  - `cspmTypeId` (number double): The numeric type identifier of the linked CSPM rule.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `detectionMethod` (string): The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
  - `docLink` (string): Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
  - `domain` (string): The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string): A URL or reference to documentation describing the finding type and remediation guidance.
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `frameworks` (array of `RuleFramework`): The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
  - `id` (string): Unique identifier of the AppSec detection rule.
  - `isCustom` (boolean): Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
  - `isEnabled` (boolean): Indicates whether the rule is currently active. When `true`, the rule is enabled.
  - `labels` (array of string): User-defined labels assigned to the rule for organization and filtering.
  - `locationInDeliveryChain` (): The SDLC stage where this rule applies.
    - allOf:
      - `LocationInDeliveryChain`
    - (): The SDLC stage where this rule applies.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactics associated with the threat this rule detects.
  - `mitreTechniques` (array of string): The MITRE ATT&CK techniques associated with the threat this rule detects.
  - `name` (string): Name of the AppSec rule.
  - `owner` (string): The team or system that owns and maintains this rule.
  - `scanner` (`Scanner`)
  - `scannerRuleId` (string): The unique identifier of the rule within the scanner system.
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief one-line summary of what the rule detects.
  - `subCategory` (string): The subcategory that further classifies the type of security issue within the rule's category.
  - `updatedAt` (string date-time): The date and time when the rule was last updated, in ISO 8601 format.
- `PublicUnifiedRuleListResponse` (object): A paginated list of unified rule pairs.
  - A paginated list of unified rule pairs.
  - `items` (array of `PublicUnifiedRuleResponse`): The list of unified rule pairs returned for the current page.
  - `nextOffset` (number double): The offset value to use in the next request to retrieve the next page of results. Returns `null` when there are no more results.
  - `offset` (number double): The number of unified rules skipped before the current page of results. Reflects the `offset` value from the request.
  - `warnings` (array of string): A list of non-fatal warning messages generated during the list operation (for example, partial data availability from a downstream service).
- `PublicUnifiedRuleResponse` (object): Represents a unified rule pair containing both the linked AppSec and CSPM rule objects.
  - Represents a unified rule pair containing both the linked AppSec and CSPM rule objects.
  - `appsec` (`PublicDetectionRule`)
  - `cspm` (`CspmRule`)
  - `id` (string): The primary identifier of the unified rule pair. This is always the **AppSec rule ID**. Use this value for all subsequent GET, PUT, and DELETE operations on this unified rule.
  - `warnings` (array of string): A list of non-fatal warning messages generated during the operation (for example, partial data availability from a downstream service).
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The UnifiedRuleErrorCode object

Schemas:
- `UnifiedRuleErrorCode` (string, enum: CSPM_CREATE_FAILED, APPSEC_CREATE_FAILED, APPSEC_VALIDATION_FAILED, ROLLBACK_FAILED, ORPHANED_CSPM_RULE): A machine-readable error code indicating the specific failure that occurred during a unified rule operation. - `CSPM_CREATE_FAILED` — The CSPM rule creation failed. No rollback is needed. - `APPSEC_CREATE_FAILED` — The AppSec rule creation failed after the CSPM rule was created. An automatic rollback of the CSPM rule was attempted. - `APPSEC_VALIDATION_FAILED` — The AppSec rule request body failed validation. No rules were created. - `ROLLBACK_FAILED` — The automatic rollback of the CSPM rule failed after an AppSec creation error. The CSPM rule may be orphaned. Check `orphanedCspmRuleId` for the ID to clean up manually. - `ORPHANED_CSPM_RULE` — A CSPM rule exists without a linked AppSec rule.
  - (string, enum: CSPM_CREATE_FAILED, APPSEC_CREATE_FAILED, APPSEC_VALIDATION_FAILED, ROLLBACK_FAILED, ORPHANED_CSPM_RULE): A machine-readable error code indicating the specific failure that occurred during a unified rule operation. - `CSPM_CREATE_FAILED` — The CSPM rule creation failed. No rollback is needed. - `APPSEC_CREATE_FAILED` — The AppSec rule creation failed after the CSPM rule was created. An automatic rollback of the CSPM rule was attempted. - `APPSEC_VALIDATION_FAILED` — The AppSec rule request body failed validation. No rules were created. - `ROLLBACK_FAILED` — The automatic rollback of the CSPM rule failed after an AppSec creation error. The CSPM rule may be orphaned. Check `orphanedCspmRuleId` for the ID to clean up manually. - `ORPHANED_CSPM_RULE` — A CSPM rule exists without a linked AppSec rule.

## The UnifiedRuleErrorPayload object

Schemas:
- `UnifiedRuleErrorCode` (string, enum: CSPM_CREATE_FAILED, APPSEC_CREATE_FAILED, APPSEC_VALIDATION_FAILED, ROLLBACK_FAILED, ORPHANED_CSPM_RULE): A machine-readable error code indicating the specific failure that occurred during a unified rule operation. - `CSPM_CREATE_FAILED` — The CSPM rule creation failed. No rollback is needed. - `APPSEC_CREATE_FAILED` — The AppSec rule creation failed after the CSPM rule was created. An automatic rollback of the CSPM rule was attempted. - `APPSEC_VALIDATION_FAILED` — The AppSec rule request body failed validation. No rules were created. - `ROLLBACK_FAILED` — The automatic rollback of the CSPM rule failed after an AppSec creation error. The CSPM rule may be orphaned. Check `orphanedCspmRuleId` for the ID to clean up manually. - `ORPHANED_CSPM_RULE` — A CSPM rule exists without a linked AppSec rule.
  - (string, enum: CSPM_CREATE_FAILED, APPSEC_CREATE_FAILED, APPSEC_VALIDATION_FAILED, ROLLBACK_FAILED, ORPHANED_CSPM_RULE): A machine-readable error code indicating the specific failure that occurred during a unified rule operation. - `CSPM_CREATE_FAILED` — The CSPM rule creation failed. No rollback is needed. - `APPSEC_CREATE_FAILED` — The AppSec rule creation failed after the CSPM rule was created. An automatic rollback of the CSPM rule was attempted. - `APPSEC_VALIDATION_FAILED` — The AppSec rule request body failed validation. No rules were created. - `ROLLBACK_FAILED` — The automatic rollback of the CSPM rule failed after an AppSec creation error. The CSPM rule may be orphaned. Check `orphanedCspmRuleId` for the ID to clean up manually. - `ORPHANED_CSPM_RULE` — A CSPM rule exists without a linked AppSec rule.
- `UnifiedRuleErrorPayload` (object): The error response body returned when a unified rule operation fails.
  - The error response body returned when a unified rule operation fails.
  - `code` (required): A machine-readable error code identifying the specific failure type.
    - allOf:
      - `UnifiedRuleErrorCode`
    - (): A machine-readable error code identifying the specific failure type.
  - `details` (): Additional structured details about the error, if available.
  - `error` (string, required): A human-readable message describing the error that occurred.
  - `orphanedCspmRuleId` (string): The ID of the CSPM rule that was created but could not be rolled back. Present only when `code` is `ROLLBACK_FAILED` or `ORPHANED_CSPM_RULE`. Use this ID to manually delete the orphaned CSPM rule.
  - `retriable` (boolean): Indicates whether the failed operation can be safely retried. When `true`, the error is transient and retrying the request may succeed.

## The ModuleResult\_PublicDetectionRule\_ object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
- `ModuleResult_PublicDetectionRule_` (): The per-rule result for the AppSec rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the AppSec rule operation succeeded, failed, or was skipped.
  - anyOf:
    - The AppSec rule operation completed successfully.
    - `rule` (required): The updated AppSec rule object. Present only when `status` is `success`.
      - allOf:
        - `PublicDetectionRule`
      - (): The updated AppSec rule object. Present only when `status` is `success`.
    - `status` (string, required, enum: success): Indicates the AppSec rule operation completed successfully.
    - The AppSec rule operation failed.
    - `error` (string, required): A human-readable message describing why the AppSec rule operation failed.
    - `status` (string, required, enum: failed): Indicates the AppSec rule operation failed.
    - The AppSec rule operation was skipped because no AppSec fields were included in the request.
    - `status` (string, required, enum: skipped): Indicates the AppSec rule operation was skipped (for example, because no AppSec fields were included in the update request).
  - (): The per-rule result for the AppSec rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the AppSec rule operation succeeded, failed, or was skipped.
- `PublicDetectionRule` (object): Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - `category` (string): The security category of the rule.
  - `clonedFrom` (string): The name of the original rule that this rule was cloned from, if applicable.
  - `clonedFromRuleId` (string): The unique identifier of the original rule that this rule was cloned from, if applicable.
  - `cloudProvider` (): The cloud provider associated with this rule.
    - allOf:
      - `CloudProvider`
    - (): The cloud provider associated with this rule.
  - `complianceStandards` (array of `ComplianceStandard`): The compliance standards and controls that this rule maps to.
  - `createdAt` (string date-time): The date and time when the rule was created, in ISO 8601 format.
  - `cspmRuleId` (string): The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
  - `cspmTypeId` (number double): The numeric type identifier of the linked CSPM rule.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `detectionMethod` (string): The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
  - `docLink` (string): Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
  - `domain` (string): The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string): A URL or reference to documentation describing the finding type and remediation guidance.
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `frameworks` (array of `RuleFramework`): The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
  - `id` (string): Unique identifier of the AppSec detection rule.
  - `isCustom` (boolean): Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
  - `isEnabled` (boolean): Indicates whether the rule is currently active. When `true`, the rule is enabled.
  - `labels` (array of string): User-defined labels assigned to the rule for organization and filtering.
  - `locationInDeliveryChain` (): The SDLC stage where this rule applies.
    - allOf:
      - `LocationInDeliveryChain`
    - (): The SDLC stage where this rule applies.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactics associated with the threat this rule detects.
  - `mitreTechniques` (array of string): The MITRE ATT&CK techniques associated with the threat this rule detects.
  - `name` (string): Name of the AppSec rule.
  - `owner` (string): The team or system that owns and maintains this rule.
  - `scanner` (`Scanner`)
  - `scannerRuleId` (string): The unique identifier of the rule within the scanner system.
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief one-line summary of what the rule detects.
  - `subCategory` (string): The subcategory that further classifies the type of security issue within the rule's category.
  - `updatedAt` (string date-time): The date and time when the rule was last updated, in ISO 8601 format.
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The ModuleResult\_CspmRule\_ object

Schemas:
- `CspmRule` (object): Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `complianceMetadata` (array of `Record_string.unknown_`): Compliance framework metadata associated with this rule, such as control IDs and standard names.
  - `deleted` (boolean): Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
  - `id` (string): Unique identifier of the CSPM rule.
  - `labels` (array of string): User-defined labels assigned to the CSPM rule for organization and filtering.
  - `lastModifiedBy` (string): The username or identifier of the user who last modified this CSPM rule.
  - `metadata` (): Additional key-value metadata associated with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata associated with the CSPM rule.
  - `name` (string): Human-readable display name of the CSPM rule.
  - `owner` (string): The team or system that owns and maintains this CSPM rule.
  - `providers` (array of string): The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
  - `query` (): The query definition used by the CSPM rule to evaluate cloud resources.
    - allOf:
      - `Record_string.unknown_`
    - (): The query definition used by the CSPM rule to evaluate cloud resources.
  - `severity` (string): The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
  - `type` (string): The type classification of the CSPM rule (for example, `Config` or `Network`).
  - `version` (string): The version identifier of the CSPM rule definition.
- `ModuleResult_CspmRule_` (): The per-rule result for the CSPM rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the CSPM rule operation succeeded, failed, or was skipped.
  - anyOf:
    - The CSPM rule operation completed successfully.
    - `rule` (required): The updated CSPM rule object. Present only when `status` is `success`.
      - allOf:
        - `CspmRule`
      - (): The updated CSPM rule object. Present only when `status` is `success`.
    - `status` (string, required, enum: success): Indicates the CSPM rule operation completed successfully.
    - The CSPM rule operation failed.
    - `error` (string, required): A human-readable message describing why the CSPM rule operation failed.
    - `status` (string, required, enum: failed): Indicates the CSPM rule operation failed.
    - The CSPM rule operation was skipped because no CSPM fields were included in the request.
    - `status` (string, required, enum: skipped): Indicates the CSPM rule operation was skipped (for example, because no CSPM fields were included in the update request).
  - (): The per-rule result for the CSPM rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the CSPM rule operation succeeded, failed, or was skipped.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The PublicUnifiedRuleMultiStatusResponse object

Schemas:
- `CloudProvider` (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
  - (string, enum: ALIBABA_CLOUD, AWS, Azure, GCP, ORACLE, OTHER): The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
- `ComplianceStandard` (object): Represents a compliance standard and its associated controls that a rule maps to.
  - Represents a compliance standard and its associated controls that a rule maps to.
  - `controls` (array of `Control`, required): The list of compliance controls within this standard that the rule satisfies.
  - `standardName` (string, required): The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
- `Control` (object): Represents a single compliance control within a compliance standard.
  - Represents a single compliance control within a compliance standard.
  - `controlDefinition` (string, required): The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
  - `controlName` (string, required): The human-readable name of the compliance control.
- `CspmRule` (object): Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `complianceMetadata` (array of `Record_string.unknown_`): Compliance framework metadata associated with this rule, such as control IDs and standard names.
  - `deleted` (boolean): Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
  - `id` (string): Unique identifier of the CSPM rule.
  - `labels` (array of string): User-defined labels assigned to the CSPM rule for organization and filtering.
  - `lastModifiedBy` (string): The username or identifier of the user who last modified this CSPM rule.
  - `metadata` (): Additional key-value metadata associated with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata associated with the CSPM rule.
  - `name` (string): Human-readable display name of the CSPM rule.
  - `owner` (string): The team or system that owns and maintains this CSPM rule.
  - `providers` (array of string): The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
  - `query` (): The query definition used by the CSPM rule to evaluate cloud resources.
    - allOf:
      - `Record_string.unknown_`
    - (): The query definition used by the CSPM rule to evaluate cloud resources.
  - `severity` (string): The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
  - `type` (string): The type classification of the CSPM rule (for example, `Config` or `Network`).
  - `version` (string): The version identifier of the CSPM rule definition.
- `FindingCategory` (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
  - (string, enum: Code, Configuration, Data, Vulnerability): The high-level category of the security finding detected by the rule. - `Code` — A finding related to source code or application logic. - `Configuration` — A finding related to infrastructure or service misconfiguration. - `Data` — A finding related to data exposure or data handling. - `Vulnerability` — A finding related to a known software vulnerability.
- `LocationInDeliveryChain` (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
  - (string, enum: BUILD, DEPENDENCIES, DEPLOY, DEV_SOURCE, DEVELOPMENT, Runtime, SOURCE): Represents the stage in the software development lifecycle (SDLC) where the rule applies. - `BUILD` — The build stage of the pipeline. - `DEPENDENCIES` — The dependency management stage. - `DEPLOY` — The deployment stage. - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead. - `DEVELOPMENT` — The development stage (source code). - `Runtime` — The runtime environment. - `SOURCE` — The source code repository stage.
- `ModuleResult_CspmRule_` (): The per-rule result for the CSPM rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the CSPM rule operation succeeded, failed, or was skipped.
  - anyOf:
    - The CSPM rule operation completed successfully.
    - `rule` (required): The updated CSPM rule object. Present only when `status` is `success`.
      - allOf:
        - `CspmRule`
      - (): The updated CSPM rule object. Present only when `status` is `success`.
    - `status` (string, required, enum: success): Indicates the CSPM rule operation completed successfully.
    - The CSPM rule operation failed.
    - `error` (string, required): A human-readable message describing why the CSPM rule operation failed.
    - `status` (string, required, enum: failed): Indicates the CSPM rule operation failed.
    - The CSPM rule operation was skipped because no CSPM fields were included in the request.
    - `status` (string, required, enum: skipped): Indicates the CSPM rule operation was skipped (for example, because no CSPM fields were included in the update request).
  - (): The per-rule result for the CSPM rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the CSPM rule operation succeeded, failed, or was skipped.
- `ModuleResult_PublicDetectionRule_` (): The per-rule result for the AppSec rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the AppSec rule operation succeeded, failed, or was skipped.
  - anyOf:
    - The AppSec rule operation completed successfully.
    - `rule` (required): The updated AppSec rule object. Present only when `status` is `success`.
      - allOf:
        - `PublicDetectionRule`
      - (): The updated AppSec rule object. Present only when `status` is `success`.
    - `status` (string, required, enum: success): Indicates the AppSec rule operation completed successfully.
    - The AppSec rule operation failed.
    - `error` (string, required): A human-readable message describing why the AppSec rule operation failed.
    - `status` (string, required, enum: failed): Indicates the AppSec rule operation failed.
    - The AppSec rule operation was skipped because no AppSec fields were included in the request.
    - `status` (string, required, enum: skipped): Indicates the AppSec rule operation was skipped (for example, because no AppSec fields were included in the update request).
  - (): The per-rule result for the AppSec rule in a multi-status operation (such as a partial update or partial delete). Indicates whether the AppSec rule operation succeeded, failed, or was skipped.
- `PublicDetectionRule` (object): Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
  - `category` (string): The security category of the rule.
  - `clonedFrom` (string): The name of the original rule that this rule was cloned from, if applicable.
  - `clonedFromRuleId` (string): The unique identifier of the original rule that this rule was cloned from, if applicable.
  - `cloudProvider` (): The cloud provider associated with this rule.
    - allOf:
      - `CloudProvider`
    - (): The cloud provider associated with this rule.
  - `complianceStandards` (array of `ComplianceStandard`): The compliance standards and controls that this rule maps to.
  - `createdAt` (string date-time): The date and time when the rule was created, in ISO 8601 format.
  - `cspmRuleId` (string): The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
  - `cspmTypeId` (number double): The numeric type identifier of the linked CSPM rule.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `detectionMethod` (string): The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
  - `docLink` (string): Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
  - `domain` (string): The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
  - `findingCategory` (`FindingCategory`)
  - `findingDocs` (string): A URL or reference to documentation describing the finding type and remediation guidance.
  - `findingTypeId` (number double): The numeric identifier of the finding type associated with this rule.
  - `frameworks` (array of `RuleFramework`): The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
  - `id` (string): Unique identifier of the AppSec detection rule.
  - `isCustom` (boolean): Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
  - `isEnabled` (boolean): Indicates whether the rule is currently active. When `true`, the rule is enabled.
  - `labels` (array of string): User-defined labels assigned to the rule for organization and filtering.
  - `locationInDeliveryChain` (): The SDLC stage where this rule applies.
    - allOf:
      - `LocationInDeliveryChain`
    - (): The SDLC stage where this rule applies.
  - `mitreTactics` (array of string): The MITRE ATT&CK tactics associated with the threat this rule detects.
  - `mitreTechniques` (array of string): The MITRE ATT&CK techniques associated with the threat this rule detects.
  - `name` (string): Name of the AppSec rule.
  - `owner` (string): The team or system that owns and maintains this rule.
  - `scanner` (`Scanner`)
  - `scannerRuleId` (string): The unique identifier of the rule within the scanner system.
  - `severity` (`Severity`)
  - `shortDescription` (string): A brief one-line summary of what the rule detects.
  - `subCategory` (string): The subcategory that further classifies the type of security issue within the rule's category.
  - `updatedAt` (string date-time): The date and time when the rule was last updated, in ISO 8601 format.
- `PublicUnifiedRuleMultiStatusResponse` (object): The response body returned when a unified rule operation partially succeeds (HTTP 207). Contains per-rule status details for both the AppSec and CSPM rule operations.
  - The response body returned when a unified rule operation partially succeeds (HTTP 207). Contains per-rule status details for both the AppSec and CSPM rule operations.
  - `appsec` (required): The result of the AppSec rule operation, indicating whether it succeeded, failed, or was skipped.
    - allOf:
      - `ModuleResult_PublicDetectionRule_`
    - (): The result of the AppSec rule operation, indicating whether it succeeded, failed, or was skipped.
  - `cspm` (required): The result of the CSPM rule operation, indicating whether it succeeded, failed, or was skipped.
    - allOf:
      - `ModuleResult_CspmRule_`
      - `cspmRuleId` (string): The unique identifier of the CSPM rule involved in the operation.
    - (): The result of the CSPM rule operation, indicating whether it succeeded, failed, or was skipped.
  - `id` (string, required): The primary identifier of the unified rule pair. This is always the AppSec rule ID.
  - `warnings` (array of string): A list of non-fatal warning messages generated during the operation.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
- `RuleFramework` (object): Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
  - `definition` (string): The YAML or structured rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to the external definition or documentation for this framework rule.
  - `name` (string, required): The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
  - `remediationIds` (array of string): A list of remediation identifiers that link to automated fix actions for this framework.
  - `resourceTypes` (array of string): The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
- `Scanner` (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: CICD, IAC, SAST, SCA, SECRETS): The type of security scanner used to detect findings. - `CICD` — CI/CD pipeline security scanner. - `IAC` — Infrastructure as Code (IaC) security scanner. - `SAST` — Static Application Security Testing scanner. - `SCA` — Software Composition Analysis scanner. - `SECRETS` — Secrets detection scanner.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The CreateCspmRuleParams object

Schemas:
- `CreateCspmRuleParams` (object): The request parameters for creating a new CSPM rule as part of a unified rule pair.
  - The request parameters for creating a new CSPM rule as part of a unified rule pair.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `class` (string): The rule class used for internal categorization.
  - `complianceMetadata` (): Compliance framework metadata to associate with the CSPM rule, such as control IDs and standard names. Accepts either a single object or an array of objects.
    - anyOf:
      - `Record_string.unknown_`
      - (array of `Record_string.unknown_`)
    - (): Compliance framework metadata to associate with the CSPM rule, such as control IDs and standard names. Accepts either a single object or an array of objects.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Whether the CSPM rule should be active immediately after creation. Defaults to `true`.
  - `labels` (array of string): User-defined labels to assign to the CSPM rule for organization and filtering.
  - `metadata` (): Additional key-value metadata to associate with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata to associate with the CSPM rule.
  - `name` (string, required): The display name for the new CSPM rule. Must be unique within your tenant.
  - `query` (required): The query definition that the CSPM rule uses to evaluate cloud resources. Provide at least one query format (`rql`, `xql`, or `json`).
    - allOf:
      - `CspmQuery`
    - (): The query definition that the CSPM rule uses to evaluate cloud resources. Provide at least one query format (`rql`, `xql`, or `json`).
  - `severity` (string, required): The priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `type` (string): The rule type classification (for example, `Config`, `Network`).
- `CspmQuery` (object): The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - (any key: )
  - The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - `json` (): The query expressed as a structured JSON object.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object.
  - `prisma_json` (): The query expressed as a structured JSON object in Prisma Cloud format.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object in Prisma Cloud format.
  - `rql` (string): The RQL (Resource Query Language) query string used to evaluate cloud resources in Prisma Cloud (for example, `config where cloud.type = 'aws' AND api.name = 'aws-s3api-get-bucket-encryption'`).
  - `type` (string): The query type that determines how the query is evaluated (for example, `Config`, `Network`, `Event`).
  - `xql` (string): The XQL (Cortex Query Language) query string used to evaluate cloud resources.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The CreateAppsecRuleParams object

Schemas:
- `CreateAppsecRuleParams` (object): The request parameters for creating the AppSec rule portion of a unified rule pair. The `cspmRuleId`, `cspmTypeId`, and `shouldConnectToCspm` fields are managed automatically by the unified rule endpoint and must not be included in the request.
  - The request parameters for creating the AppSec rule portion of a unified rule pair. The `cspmRuleId`, `cspmTypeId`, and `shouldConnectToCspm` fields are managed automatically by the unified rule endpoint and must not be included in the request.
  - `category` (required): The security category for this rule. Use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
    - allOf:
      - `CustomRuleCategory`
    - (): The security category for this rule. Use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
  - `clonedFromRuleId` (string): The unique identifier of the rule this rule was cloned from, if applicable.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `frameworks` (array of `FrameworkRequestParams`, required): The list of IaC frameworks or languages this rule applies to, along with their detection definitions. At least one framework is required.
  - `labels` (array of string): User-defined labels to assign to the rule for organization and filtering.
  - `name` (string, required): The display name for the new AppSec rule. Must be unique within your tenant.
  - `scanner` (required): The scanner type for this custom rule. Only `IAC` and `SECRETS` are supported for custom rule creation.
    - allOf:
      - `CustomRuleScanner`
    - (): The scanner type for this custom rule. Only `IAC` and `SECRETS` are supported for custom rule creation.
  - `severity` (required): The priority level for findings detected by this AppSec rule.
    - allOf:
      - `Severity`
    - (): The priority level for findings detected by this AppSec rule.
  - `subCategory` (): The subcategory that further classifies the security issue. Applicable to `IAC` rules only.
    - allOf:
      - `CustomRuleIacSubCategory`
    - (): The subcategory that further classifies the security issue. Applicable to `IAC` rules only.
- `CustomRuleCategory` (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
  - anyOf:
    - `CustomRuleIacCategory`
    - `CustomRuleSecretsCategory`
  - (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
- `CustomRuleIacSubCategory` (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
  - (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
- `CustomRuleScanner` (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
- `FrameworkName` (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
  - (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
- `FrameworkRequestParams` (object): The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - `definition` (string): The YAML rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to an external definition for this framework rule.
  - `name` (required): The IaC framework or language this definition applies to.
    - allOf:
      - `FrameworkName`
    - (): The IaC framework or language this definition applies to.
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The CreateUnifiedRuleRequest object

Schemas:
- `CreateAppsecRuleParams` (object): The request parameters for creating the AppSec rule portion of a unified rule pair. The `cspmRuleId`, `cspmTypeId`, and `shouldConnectToCspm` fields are managed automatically by the unified rule endpoint and must not be included in the request.
  - The request parameters for creating the AppSec rule portion of a unified rule pair. The `cspmRuleId`, `cspmTypeId`, and `shouldConnectToCspm` fields are managed automatically by the unified rule endpoint and must not be included in the request.
  - `category` (required): The security category for this rule. Use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
    - allOf:
      - `CustomRuleCategory`
    - (): The security category for this rule. Use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
  - `clonedFromRuleId` (string): The unique identifier of the rule this rule was cloned from, if applicable.
  - `description` (string): A human-readable explanation of what the rule detects and why it matters.
  - `frameworks` (array of `FrameworkRequestParams`, required): The list of IaC frameworks or languages this rule applies to, along with their detection definitions. At least one framework is required.
  - `labels` (array of string): User-defined labels to assign to the rule for organization and filtering.
  - `name` (string, required): The display name for the new AppSec rule. Must be unique within your tenant.
  - `scanner` (required): The scanner type for this custom rule. Only `IAC` and `SECRETS` are supported for custom rule creation.
    - allOf:
      - `CustomRuleScanner`
    - (): The scanner type for this custom rule. Only `IAC` and `SECRETS` are supported for custom rule creation.
  - `severity` (required): The priority level for findings detected by this AppSec rule.
    - allOf:
      - `Severity`
    - (): The priority level for findings detected by this AppSec rule.
  - `subCategory` (): The subcategory that further classifies the security issue. Applicable to `IAC` rules only.
    - allOf:
      - `CustomRuleIacSubCategory`
    - (): The subcategory that further classifies the security issue. Applicable to `IAC` rules only.
- `CreateCspmRuleParams` (object): The request parameters for creating a new CSPM rule as part of a unified rule pair.
  - The request parameters for creating a new CSPM rule as part of a unified rule pair.
  - `assetTypes` (array of string): The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
  - `class` (string): The rule class used for internal categorization.
  - `complianceMetadata` (): Compliance framework metadata to associate with the CSPM rule, such as control IDs and standard names. Accepts either a single object or an array of objects.
    - anyOf:
      - `Record_string.unknown_`
      - (array of `Record_string.unknown_`)
    - (): Compliance framework metadata to associate with the CSPM rule, such as control IDs and standard names. Accepts either a single object or an array of objects.
  - `description` (string): A human-readable explanation of what the CSPM rule checks and why it matters.
  - `enabled` (boolean): Whether the CSPM rule should be active immediately after creation. Defaults to `true`.
  - `labels` (array of string): User-defined labels to assign to the CSPM rule for organization and filtering.
  - `metadata` (): Additional key-value metadata to associate with the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): Additional key-value metadata to associate with the CSPM rule.
  - `name` (string, required): The display name for the new CSPM rule. Must be unique within your tenant.
  - `query` (required): The query definition that the CSPM rule uses to evaluate cloud resources. Provide at least one query format (`rql`, `xql`, or `json`).
    - allOf:
      - `CspmQuery`
    - (): The query definition that the CSPM rule uses to evaluate cloud resources. Provide at least one query format (`rql`, `xql`, or `json`).
  - `severity` (string, required): The priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `type` (string): The rule type classification (for example, `Config`, `Network`).
- `CreateUnifiedRuleRequest` (object): The request body for creating a unified rule pair. Both the `cspm` and `appsec` rule definitions are required. The endpoint creates the CSPM rule first, then creates the AppSec rule with the CSPM rule ID automatically injected to link the two rules. If the AppSec rule creation fails, the CSPM rule is automatically rolled back.
  - The request body for creating a unified rule pair. Both the `cspm` and `appsec` rule definitions are required. The endpoint creates the CSPM rule first, then creates the AppSec rule with the CSPM rule ID automatically injected to link the two rules. If the AppSec rule creation fails, the CSPM rule is automatically rolled back.
  - `appsec` (required): The definition for the AppSec IaC rule to create. This rule evaluates IaC configurations in code repositories. The CSPM rule ID is automatically injected to link the two rules.
    - allOf:
      - `CreateAppsecRuleParams`
    - (): The definition for the AppSec IaC rule to create. This rule evaluates IaC configurations in code repositories. The CSPM rule ID is automatically injected to link the two rules.
  - `cspm` (required): The definition for the CSPM rule to create. This rule evaluates deployed cloud infrastructure at runtime.
    - allOf:
      - `CreateCspmRuleParams`
    - (): The definition for the CSPM rule to create. This rule evaluates deployed cloud infrastructure at runtime.
- `CspmQuery` (object): The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - (any key: )
  - The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
  - `json` (): The query expressed as a structured JSON object.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object.
  - `prisma_json` (): The query expressed as a structured JSON object in Prisma Cloud format.
    - allOf:
      - `Record_string.unknown_`
    - (): The query expressed as a structured JSON object in Prisma Cloud format.
  - `rql` (string): The RQL (Resource Query Language) query string used to evaluate cloud resources in Prisma Cloud (for example, `config where cloud.type = 'aws' AND api.name = 'aws-s3api-get-bucket-encryption'`).
  - `type` (string): The query type that determines how the query is evaluated (for example, `Config`, `Network`, `Event`).
  - `xql` (string): The XQL (Cortex Query Language) query string used to evaluate cloud resources.
- `CustomRuleCategory` (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
  - anyOf:
    - `CustomRuleIacCategory`
    - `CustomRuleSecretsCategory`
  - (): The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
- `CustomRuleIacCategory` (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
  - (string, enum: AI_ML, COMPUTE, IAM, KUBERNETES, LOGGING, MONITORING, NETWORKING, PUBLIC, STORAGE): The security category for a custom IaC rule. - `AI_ML` — AI and machine learning resource security. - `COMPUTE` — Compute resource security. - `IAM` — Identity and access management. - `KUBERNETES` — Kubernetes cluster security. - `LOGGING` — Logging and audit trail configuration. - `MONITORING` — Monitoring and alerting configuration. - `NETWORKING` — Network security and exposure. - `PUBLIC` — Public exposure of resources. - `STORAGE` — Storage resource security.
- `CustomRuleIacSubCategory` (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
  - (string, enum: ACCESS_CONTROL, ADMIN_INTERFACES, ALERTING, ALERTING_AND_NOTIFICATIONS, APIS, AUTHENTICATION_POLICIES, BACKUPS, CREDENTIAL_EXPOSURE, DATABASE_ENDPOINTS, DEFAULT_CREDENTIALS_OR_AUTH, DISABLED_OR_MISSING, EGRESS_CONTROLS, ENCRYPTION, ENCRYPTION_AND_PROTOCOLS, EXPIRED_KEY_CONTROLS, FLOW_LOGS, FORMATS, GUARDRAILS, INGRESS_CONTROLS, LOAD_BALANCING, LOGGING_AND_MONITORING, MANAGEMENT_SERVICES_EXPOSURE, MFA, NATIVE_SECURITY_CONTROLS, NETWORK_POLICIES, OVERPROVISIONED, OVERLY_PERMISSIVE, PERFORMANCE_MONITORING, PERMISSIONS, PUBLIC_EXPOSURE, REDUNDANCY, REPLICATION, RESOURCE_HEALTH, RESOURCE_MANAGEMENT, RETENTION, RISKY_MODELS, ROLE_SEPARATION, SENSITIVE_PORTS, SHARED, STARTUP_SCRIPT_LEAKS, STORAGE, STORAGE_BUCKETS, TAGS_AND_METADATA, UNDER_USE, UNINTEGRATED, UNSANCTIONED_RESOURCE_OR_TYPE, UNUSED, VERSIONING, VPC_VCN_VNET): The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
- `CustomRuleScanner` (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.
  - (string, enum: IAC, SECRETS): The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation. - `IAC` — Infrastructure as Code security scanner. - `SECRETS` — Secrets detection scanner.
- `CustomRuleSecretsCategory` (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
  - (string, enum: API_KEYS, DATABASE_CREDENTIALS, ENCRYPTION_KEYS, CLOUD_SERVICE_PROVIDER_KEYS, SSH_KEYS, ENVIRONMENT_VARIABLES, SENSITIVE_TOKENS, THIRD_PARTY_SERVICES): The security category for a custom Secrets rule. - `API_KEYS` — API key secrets. - `DATABASE_CREDENTIALS` — Database credential secrets. - `ENCRYPTION_KEYS` — Encryption key secrets. - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets. - `SSH_KEYS` — SSH private key secrets. - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables. - `SENSITIVE_TOKENS` — Sensitive authentication tokens. - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
- `FrameworkName` (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
  - (string, enum: ANSIBLE, ARM, BICEP, CI_CD_AZURE_ORG, CI_CD_AZURE_REPO, CI_CD_BITBUCKET_ORG, CI_CD_BITBUCKET_REPO, CI_CD_CIMATCH, CI_CD_CIRCLE_CI, CI_CD_CROSS_SYSTEM, CI_CD_DEPPY, CI_CD_GITHUB_ORG, CI_CD_GITHUB_REPO, CI_CD_GITLAB_ORG, CI_CD_GITLAB_REPO, CI_CD_JENKINS_CI, CI_CD_SUPPLY_CHAIN_TOOLS, CLOUDFORMATION, DOCKERFILE, GIT, HELM, KUBERNETES, KUSTOMIZE, OPENAPI, SECRETS, SERVERLESS, TERRAFORM, TERRAFORMPLAN): The IaC framework or language that a rule definition applies to.
- `FrameworkRequestParams` (object): The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
  - `definition` (string): The YAML rule definition used to detect the security issue within this framework.
  - `definitionLink` (string): A URL linking to an external definition for this framework rule.
  - `name` (required): The IaC framework or language this definition applies to.
    - allOf:
      - `FrameworkName`
    - (): The IaC framework or language this definition applies to.
  - `remediationDescription` (string): A human-readable description of how to remediate the detected issue within this framework.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
- `Severity` (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.
  - (string, enum: CRITICAL, HIGH, MEDIUM, LOW, INFO): The priority level assigned to findings detected by the rule. - `CRITICAL` — Highest priority. Requires immediate attention. - `HIGH` — High priority. Should be addressed promptly. - `MEDIUM` — Medium priority. Should be addressed in the near term. - `LOW` — Low priority. Address when resources allow. - `INFO` — Informational only. No immediate action required.

## The Partial\_CspmRule\_ object

Schemas:
- `Partial_CspmRule_` (): A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
  - A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
  - `assetTypes` (array of string): The updated list of cloud asset types that this CSPM rule evaluates.
  - `complianceMetadata` (array of `Record_string.unknown_`): The updated compliance framework metadata for the CSPM rule.
  - `deleted` (boolean): Whether the CSPM rule should be soft-deleted.
  - `description` (string): The updated human-readable explanation of what the CSPM rule checks.
  - `enabled` (boolean): Whether the CSPM rule should be active. Set to `true` to enable or `false` to disable.
  - `id` (string): Unique identifier of the CSPM rule. Read-only in update requests.
  - `labels` (array of string): The updated list of user-defined labels for the CSPM rule.
  - `lastModifiedBy` (string): The username of the user who last modified this CSPM rule. Read-only in update requests.
  - `metadata` (): The updated key-value metadata for the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): The updated key-value metadata for the CSPM rule.
  - `name` (string): The updated display name for the CSPM rule.
  - `owner` (string): The updated owner of the CSPM rule.
  - `providers` (array of string): The updated list of cloud providers associated with this CSPM rule.
  - `query` (): The updated query definition for the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): The updated query definition for the CSPM rule.
  - `severity` (string): The updated priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided rule. Read-only in update requests.
  - `type` (string): The type classification of the CSPM rule.
  - `version` (string): The updated version identifier of the CSPM rule definition.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.

## The Partial\_Omit\_ModifyRuleParams.cspmRuleId\_\_ object

Schemas:
- `Partial_Omit_ModifyRuleParams.cspmRuleId__` (): A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
  - A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
  - `labels` (array of string): The updated list of user-defined labels for the AppSec rule.

## The UpdateUnifiedRuleRequest object

Schemas:
- `Partial_CspmRule_` (): A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
  - A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
  - `assetTypes` (array of string): The updated list of cloud asset types that this CSPM rule evaluates.
  - `complianceMetadata` (array of `Record_string.unknown_`): The updated compliance framework metadata for the CSPM rule.
  - `deleted` (boolean): Whether the CSPM rule should be soft-deleted.
  - `description` (string): The updated human-readable explanation of what the CSPM rule checks.
  - `enabled` (boolean): Whether the CSPM rule should be active. Set to `true` to enable or `false` to disable.
  - `id` (string): Unique identifier of the CSPM rule. Read-only in update requests.
  - `labels` (array of string): The updated list of user-defined labels for the CSPM rule.
  - `lastModifiedBy` (string): The username of the user who last modified this CSPM rule. Read-only in update requests.
  - `metadata` (): The updated key-value metadata for the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): The updated key-value metadata for the CSPM rule.
  - `name` (string): The updated display name for the CSPM rule.
  - `owner` (string): The updated owner of the CSPM rule.
  - `providers` (array of string): The updated list of cloud providers associated with this CSPM rule.
  - `query` (): The updated query definition for the CSPM rule.
    - allOf:
      - `Record_string.unknown_`
    - (): The updated query definition for the CSPM rule.
  - `severity` (string): The updated priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.
  - `systemDefault` (boolean): Indicates whether this is a system-provided rule. Read-only in update requests.
  - `type` (string): The type classification of the CSPM rule.
  - `version` (string): The updated version identifier of the CSPM rule definition.
- `Partial_Omit_ModifyRuleParams.cspmRuleId__` (): A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
  - A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
  - `labels` (array of string): The updated list of user-defined labels for the AppSec rule.
- `Record_string.unknown_` (object): A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
  - (any key: )
  - A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
- `UpdateUnifiedRuleRequest` (object): The request body for updating a unified rule pair. Include only the rule object or fields you want to update. You can update the CSPM rule, the AppSec rule, or both in a single request.
  - The request body for updating a unified rule pair. Include only the rule object or fields you want to update. You can update the CSPM rule, the AppSec rule, or both in a single request.
  - `appsec` (): The fields to update on the AppSec rule. Include only the fields you want to change.
    - allOf:
      - `Partial_Omit_ModifyRuleParams.cspmRuleId__`
    - (): The fields to update on the AppSec rule. Include only the fields you want to change.
  - `cspm` (): The fields to update on the CSPM rule. Include only the fields you want to change.
    - allOf:
      - `Partial_CspmRule_`
    - (): The fields to update on the CSPM rule. Include only the fields you want to change.
