# Models

Path: Cortex Cloud APIs > Unified Rules > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/unified-rules/models
Part: 2 of 10
## The CloudProvider object

```yaml
components:
  schemas:
    CloudProvider:
      description: The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is `null`.
      enum:
      - ALIBABA_CLOUD
      - AWS
      - Azure
      - GCP
      - ORACLE
      - OTHER
      type: string
```

## The Category object

```yaml
components:
  schemas:
    Category:
      description: The security category of an AppSec rule. Categories classify the type of security issue the rule detects.
      enum:
      - AI_ML
      - API_KEYS
      - API_SECURITY
      - ACCESS_AUTH
      - ARTIFACT_INTEGRITY_VALIDATION
      - BUFFER
      - SUPPLY_CHAIN
      - CLOUD_SERVICE_PROVIDER_KEYS
      - COMPUTE
      - CONFIGURATION_DEPLOYMENT
      - CREDENTIAL_HYGIENE
      - CREDENTIALS_MGMT
      - CRYPTOGRAPHIC
      - DATA_EXPOSURE
      - DATA_PROTECTION
      - DATABASE_CREDENTIALS
      - DEPENDENCY_CHAINS
      - DESERIALIZATION
      - DRIFT
      - ENCRYPTION
      - ENCRYPTION_KEYS
      - ENVIRONMENT_VARIABLES
      - FLOW_CONTROL_MECHANISM
      - GENERAL
      - IAM
      - IDENTIFY_ACCESS_MANAGEMENT
      - IDENTITY_ACCESS_MANAGEMENT
      - INJECTION
      - INPUT_VALIDATION
      - KUBERNETES
      - LICENSES
      - LOGGING
      - LOGGING_AND_VISIBILITY
      - MONITORING
      - NETWORK_RISKS
      - NETWORKING
      - NON_PERMISSIVE
      - OTHER_SAST
      - PIPELINE_BASED_ACCESS_CONTROLS
      - PIPELINE_CONFIGURATION
      - PIPELINE_FLOW_CONTROL
      - POLICY3D
      - PPE
      - PUBLIC
      - PUBLIC_EXPOSURE
      - RESOURCE_MGMT
      - SCM_SYSTEM_CONFIGURATION
      - SSH_KEYS
      - SAST
      - SCA
      - SECRETS
      - SECURE_CODING
      - SENSITIVE_TOKENS
      - SESSION_MGMT
      - STORAGE
      - STRONG_COPYLEFT
      - SUPPLY CHAIN
      - SYSTEM_CONFIGURATION
      - THIRD_PARTY_SERVICES
      - TOOLS_OPERATIONAL_RISKS
      - VULNERABILITIES
      - WEAK_COPYLEFT
      type: string
```

## The Scanner object

```yaml
components:
  schemas:
    Scanner:
      description: |-
        The type of security scanner used to detect findings.
        - `CICD` — CI/CD pipeline security scanner.
        - `IAC` — Infrastructure as Code (IaC) security scanner.
        - `SAST` — Static Application Security Testing scanner.
        - `SCA` — Software Composition Analysis scanner.
        - `SECRETS` — Secrets detection scanner.
      enum:
      - CICD
      - IAC
      - SAST
      - SCA
      - SECRETS
      type: string
```

## The CustomRuleScanner object

```yaml
components:
  schemas:
    CustomRuleScanner:
      description: |-
        The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation.
        - `IAC` — Infrastructure as Code security scanner.
        - `SECRETS` — Secrets detection scanner.
      enum:
      - IAC
      - SECRETS
      type: string
```

## The FrameworkName object

```yaml
components:
  schemas:
    FrameworkName:
      description: The IaC framework or language that a rule definition applies to.
      enum:
      - ANSIBLE
      - ARM
      - BICEP
      - CI_CD_AZURE_ORG
      - CI_CD_AZURE_REPO
      - CI_CD_BITBUCKET_ORG
      - CI_CD_BITBUCKET_REPO
      - CI_CD_CIMATCH
      - CI_CD_CIRCLE_CI
      - CI_CD_CROSS_SYSTEM
      - CI_CD_DEPPY
      - CI_CD_GITHUB_ORG
      - CI_CD_GITHUB_REPO
      - CI_CD_GITLAB_ORG
      - CI_CD_GITLAB_REPO
      - CI_CD_JENKINS_CI
      - CI_CD_SUPPLY_CHAIN_TOOLS
      - CLOUDFORMATION
      - DOCKERFILE
      - GIT
      - HELM
      - KUBERNETES
      - KUSTOMIZE
      - OPENAPI
      - SECRETS
      - SERVERLESS
      - TERRAFORM
      - TERRAFORMPLAN
      type: string
```

## The FindingCategory object

```yaml
components:
  schemas:
    FindingCategory:
      description: |-
        The high-level category of the security finding detected by the rule.
        - `Code` — A finding related to source code or application logic.
        - `Configuration` — A finding related to infrastructure or service misconfiguration.
        - `Data` — A finding related to data exposure or data handling.
        - `Vulnerability` — A finding related to a known software vulnerability.
      enum:
      - Code
      - Configuration
      - Data
      - Vulnerability
      type: string
```

## The LocationInDeliveryChain object

```yaml
components:
  schemas:
    LocationInDeliveryChain:
      description: |-
        Represents the stage in the software development lifecycle (SDLC) where the rule applies.
        - `BUILD` — The build stage of the pipeline.
        - `DEPENDENCIES` — The dependency management stage.
        - `DEPLOY` — The deployment stage.
        - `DEV_SOURCE` — Deprecated. Use `DEVELOPMENT` instead.
        - `DEVELOPMENT` — The development stage (source code).
        - `Runtime` — The runtime environment.
        - `SOURCE` — The source code repository stage.
      enum:
      - BUILD
      - DEPENDENCIES
      - DEPLOY
      - DEV_SOURCE
      - DEVELOPMENT
      - Runtime
      - SOURCE
      type: string
```

## The CustomRuleIacCategory object

```yaml
components:
  schemas:
    CustomRuleIacCategory:
      description: |-
        The security category for a custom IaC rule.
        - `AI_ML` — AI and machine learning resource security.
        - `COMPUTE` — Compute resource security.
        - `IAM` — Identity and access management.
        - `KUBERNETES` — Kubernetes cluster security.
        - `LOGGING` — Logging and audit trail configuration.
        - `MONITORING` — Monitoring and alerting configuration.
        - `NETWORKING` — Network security and exposure.
        - `PUBLIC` — Public exposure of resources.
        - `STORAGE` — Storage resource security.
      enum:
      - AI_ML
      - COMPUTE
      - IAM
      - KUBERNETES
      - LOGGING
      - MONITORING
      - NETWORKING
      - PUBLIC
      - STORAGE
      type: string
```

## The CustomRuleSecretsCategory object

```yaml
components:
  schemas:
    CustomRuleSecretsCategory:
      description: |-
        The security category for a custom Secrets rule.
        - `API_KEYS` — API key secrets.
        - `DATABASE_CREDENTIALS` — Database credential secrets.
        - `ENCRYPTION_KEYS` — Encryption key secrets.
        - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets.
        - `SSH_KEYS` — SSH private key secrets.
        - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables.
        - `SENSITIVE_TOKENS` — Sensitive authentication tokens.
        - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
      enum:
      - API_KEYS
      - DATABASE_CREDENTIALS
      - ENCRYPTION_KEYS
      - CLOUD_SERVICE_PROVIDER_KEYS
      - SSH_KEYS
      - ENVIRONMENT_VARIABLES
      - SENSITIVE_TOKENS
      - THIRD_PARTY_SERVICES
      type: string
```

## The CustomRuleCategory object

```yaml
components:
  schemas:
    CustomRuleCategory:
      description: 'The security category for a custom AppSec rule. The accepted values depend on the scanner type: use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.'
      anyOf:
      - "$ref": "#/components/schemas/CustomRuleIacCategory"
      - "$ref": "#/components/schemas/CustomRuleSecretsCategory"
    CustomRuleIacCategory:
      description: |-
        The security category for a custom IaC rule.
        - `AI_ML` — AI and machine learning resource security.
        - `COMPUTE` — Compute resource security.
        - `IAM` — Identity and access management.
        - `KUBERNETES` — Kubernetes cluster security.
        - `LOGGING` — Logging and audit trail configuration.
        - `MONITORING` — Monitoring and alerting configuration.
        - `NETWORKING` — Network security and exposure.
        - `PUBLIC` — Public exposure of resources.
        - `STORAGE` — Storage resource security.
      enum:
      - AI_ML
      - COMPUTE
      - IAM
      - KUBERNETES
      - LOGGING
      - MONITORING
      - NETWORKING
      - PUBLIC
      - STORAGE
      type: string
    CustomRuleSecretsCategory:
      description: |-
        The security category for a custom Secrets rule.
        - `API_KEYS` — API key secrets.
        - `DATABASE_CREDENTIALS` — Database credential secrets.
        - `ENCRYPTION_KEYS` — Encryption key secrets.
        - `CLOUD_SERVICE_PROVIDER_KEYS` — Cloud provider access key secrets.
        - `SSH_KEYS` — SSH private key secrets.
        - `ENVIRONMENT_VARIABLES` — Secrets exposed in environment variables.
        - `SENSITIVE_TOKENS` — Sensitive authentication tokens.
        - `THIRD_PARTY_SERVICES` — Credentials for third-party services.
      enum:
      - API_KEYS
      - DATABASE_CREDENTIALS
      - ENCRYPTION_KEYS
      - CLOUD_SERVICE_PROVIDER_KEYS
      - SSH_KEYS
      - ENVIRONMENT_VARIABLES
      - SENSITIVE_TOKENS
      - THIRD_PARTY_SERVICES
      type: string
```

## The CustomRuleIacSubCategory object

```yaml
components:
  schemas:
    CustomRuleIacSubCategory:
      description: The subcategory that further classifies the type of security issue within an IaC rule category. Subcategories are only applicable to `IAC` scanner rules.
      enum:
      - ACCESS_CONTROL
      - ADMIN_INTERFACES
      - ALERTING
      - ALERTING_AND_NOTIFICATIONS
      - APIS
      - AUTHENTICATION_POLICIES
      - BACKUPS
      - CREDENTIAL_EXPOSURE
      - DATABASE_ENDPOINTS
      - DEFAULT_CREDENTIALS_OR_AUTH
      - DISABLED_OR_MISSING
      - EGRESS_CONTROLS
      - ENCRYPTION
      - ENCRYPTION_AND_PROTOCOLS
      - EXPIRED_KEY_CONTROLS
      - FLOW_LOGS
      - FORMATS
      - GUARDRAILS
      - INGRESS_CONTROLS
      - LOAD_BALANCING
      - LOGGING_AND_MONITORING
      - MANAGEMENT_SERVICES_EXPOSURE
      - MFA
      - NATIVE_SECURITY_CONTROLS
      - NETWORK_POLICIES
      - OVERPROVISIONED
      - OVERLY_PERMISSIVE
      - PERFORMANCE_MONITORING
      - PERMISSIONS
      - PUBLIC_EXPOSURE
      - REDUNDANCY
      - REPLICATION
      - RESOURCE_HEALTH
      - RESOURCE_MANAGEMENT
      - RETENTION
      - RISKY_MODELS
      - ROLE_SEPARATION
      - SENSITIVE_PORTS
      - SHARED
      - STARTUP_SCRIPT_LEAKS
      - STORAGE
      - STORAGE_BUCKETS
      - TAGS_AND_METADATA
      - UNDER_USE
      - UNINTEGRATED
      - UNSANCTIONED_RESOURCE_OR_TYPE
      - UNUSED
      - VERSIONING
      - VPC_VCN_VNET
      type: string
```

## The Record_string.unknown_ object

```yaml
components:
  schemas:
    Record_string.unknown_:
      properties: {}
      additionalProperties: {}
      type: object
      description: A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
```

## The Control object

```yaml
components:
  schemas:
    Control:
      description: Represents a single compliance control within a compliance standard.
      properties:
        controlDefinition:
          type: string
          description: The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
        controlName:
          type: string
          description: The human-readable name of the compliance control.
      required:
      - controlDefinition
      - controlName
      type: object
      additionalProperties: false
```

## The ComplianceStandard object

```yaml
components:
  schemas:
    ComplianceStandard:
      description: Represents a compliance standard and its associated controls that a rule maps to.
      properties:
        controls:
          items:
            "$ref": "#/components/schemas/Control"
          type: array
          description: The list of compliance controls within this standard that the rule satisfies.
        standardName:
          type: string
          description: The name of the compliance standard (for example, `CIS AWS Foundations Benchmark`).
      required:
      - controls
      - standardName
      type: object
      additionalProperties: false
    Control:
      description: Represents a single compliance control within a compliance standard.
      properties:
        controlDefinition:
          type: string
          description: The unique identifier or reference code for the compliance control (for example, `CIS 2.1.1`).
        controlName:
          type: string
          description: The human-readable name of the compliance control.
      required:
      - controlDefinition
      - controlName
      type: object
      additionalProperties: false
```

## The RuleFramework object

```yaml
components:
  schemas:
    RuleFramework:
      description: Defines the IaC framework or language that a rule applies to, along with its detection definition and remediation guidance.
      properties:
        name:
          type: string
          nullable: true
          description: The name of the IaC framework or language this rule applies to (for example, `TERRAFORM`, `CLOUDFORMATION`).
        definition:
          type: string
          nullable: true
          description: The YAML or structured rule definition used to detect the security issue within this framework.
        definitionLink:
          type: string
          nullable: true
          description: A URL linking to the external definition or documentation for this framework rule.
        remediationDescription:
          type: string
          nullable: true
          description: A human-readable description of how to remediate the detected issue within this framework.
        remediationIds:
          items:
            type: string
          type: array
          nullable: true
          description: A list of remediation identifiers that link to automated fix actions for this framework.
        resourceTypes:
          items:
            type: string
          type: array
          nullable: true
          description: The list of IaC resource types that this framework rule evaluates (for example, `aws_s3_bucket`).
      required:
      - name
      type: object
      additionalProperties: false
```

## The FrameworkRequestParams object

```yaml
components:
  schemas:
    FrameworkRequestParams:
      description: The framework-specific definition for a custom AppSec rule, including the detection logic and remediation guidance.
      properties:
        name:
          description: The IaC framework or language this definition applies to.
          allOf:
          - "$ref": "#/components/schemas/FrameworkName"
        definition:
          type: string
          nullable: true
          description: The YAML rule definition used to detect the security issue within this framework.
        definitionLink:
          type: string
          nullable: true
          description: A URL linking to an external definition for this framework rule.
        remediationDescription:
          type: string
          nullable: true
          description: A human-readable description of how to remediate the detected issue within this framework.
      required:
      - name
      type: object
      additionalProperties: false
    FrameworkName:
      description: The IaC framework or language that a rule definition applies to.
      enum:
      - ANSIBLE
      - ARM
      - BICEP
      - CI_CD_AZURE_ORG
      - CI_CD_AZURE_REPO
      - CI_CD_BITBUCKET_ORG
      - CI_CD_BITBUCKET_REPO
      - CI_CD_CIMATCH
      - CI_CD_CIRCLE_CI
      - CI_CD_CROSS_SYSTEM
      - CI_CD_DEPPY
      - CI_CD_GITHUB_ORG
      - CI_CD_GITHUB_REPO
      - CI_CD_GITLAB_ORG
      - CI_CD_GITLAB_REPO
      - CI_CD_JENKINS_CI
      - CI_CD_SUPPLY_CHAIN_TOOLS
      - CLOUDFORMATION
      - DOCKERFILE
      - GIT
      - HELM
      - KUBERNETES
      - KUSTOMIZE
      - OPENAPI
      - SECRETS
      - SERVERLESS
      - TERRAFORM
      - TERRAFORMPLAN
      type: string
```

## The CspmQuery object

```yaml
components:
  schemas:
    CspmQuery:
      description: The query definition used by a CSPM rule to evaluate cloud resources. Supports multiple query formats — provide at least one.
      properties:
        type:
          type: string
          description: The query type that determines how the query is evaluated (for example, `Config`, `Network`, `Event`).
        rql:
          type: string
          description: The RQL (Resource Query Language) query string used to evaluate cloud resources in Prisma Cloud (for example, `config where cloud.type = 'aws' AND api.name = 'aws-s3api-get-bucket-encryption'`).
        xql:
          type: string
          description: The XQL (Cortex Query Language) query string used to evaluate cloud resources.
        json:
          description: The query expressed as a structured JSON object.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        prisma_json:
          description: The query expressed as a structured JSON object in Prisma Cloud format.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
      type: object
      additionalProperties: {}
    Record_string.unknown_:
      properties: {}
      additionalProperties: {}
      type: object
      description: A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
```

