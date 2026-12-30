# Models

Path: Cortex Cloud APIs > Unified Rules > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/unified-rules/models
Part: 9 of 10
## The CreateUnifiedRuleRequest object

```yaml
components:
  schemas:
    CreateUnifiedRuleRequest:
      description: |-
        The request body for creating a unified rule pair. Both the `cspm` and `appsec` rule definitions are required.

        The endpoint creates the CSPM rule first, then creates the AppSec rule with the CSPM rule ID automatically injected to link the two rules. If the AppSec rule creation fails, the CSPM rule is automatically rolled back.
      properties:
        cspm:
          description: The definition for the CSPM rule to create. This rule evaluates deployed cloud infrastructure at runtime.
          allOf:
          - "$ref": "#/components/schemas/CreateCspmRuleParams"
        appsec:
          description: The definition for the AppSec IaC rule to create. This rule evaluates IaC configurations in code repositories. The CSPM rule ID is automatically injected to link the two rules.
          allOf:
          - "$ref": "#/components/schemas/CreateAppsecRuleParams"
      required:
      - cspm
      - appsec
      type: object
      additionalProperties: false
    CreateCspmRuleParams:
      description: The request parameters for creating a new CSPM rule as part of a unified rule pair.
      properties:
        name:
          type: string
          description: The display name for the new CSPM rule. Must be unique within your tenant.
        query:
          description: The query definition that the CSPM rule uses to evaluate cloud resources. Provide at least one query format (`rql`, `xql`, or `json`).
          allOf:
          - "$ref": "#/components/schemas/CspmQuery"
        severity:
          type: string
          description: 'The priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.'
        description:
          type: string
          description: A human-readable explanation of what the CSPM rule checks and why it matters.
        type:
          type: string
          description: The rule type classification (for example, `Config`, `Network`).
        class:
          type: string
          description: The rule class used for internal categorization.
        assetTypes:
          items:
            type: string
          type: array
          description: The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
        metadata:
          description: Additional key-value metadata to associate with the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        complianceMetadata:
          anyOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
          - items:
              "$ref": "#/components/schemas/Record_string.unknown_"
            type: array
          description: Compliance framework metadata to associate with the CSPM rule, such as control IDs and standard names. Accepts either a single object or an array of objects.
        labels:
          items:
            type: string
          type: array
          description: User-defined labels to assign to the CSPM rule for organization and filtering.
        enabled:
          type: boolean
          description: Whether the CSPM rule should be active immediately after creation. Defaults to `true`.
      required:
      - name
      - query
      - severity
      type: object
      additionalProperties: false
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
    CreateAppsecRuleParams:
      description: The request parameters for creating the AppSec rule portion of a unified rule pair. The `cspmRuleId`, `cspmTypeId`, and `shouldConnectToCspm` fields are managed automatically by the unified rule endpoint and must not be included in the request.
      properties:
        name:
          type: string
          description: The display name for the new AppSec rule. Must be unique within your tenant.
        severity:
          description: The priority level for findings detected by this AppSec rule.
          allOf:
          - "$ref": "#/components/schemas/Severity"
        scanner:
          description: The scanner type for this custom rule. Only `IAC` and `SECRETS` are supported for custom rule creation.
          allOf:
          - "$ref": "#/components/schemas/CustomRuleScanner"
        frameworks:
          items:
            "$ref": "#/components/schemas/FrameworkRequestParams"
          type: array
          description: The list of IaC frameworks or languages this rule applies to, along with their detection definitions. At least one framework is required.
        category:
          description: The security category for this rule. Use `CustomRuleIacCategory` values for `IAC` rules and `CustomRuleSecretsCategory` values for `SECRETS` rules.
          allOf:
          - "$ref": "#/components/schemas/CustomRuleCategory"
        subCategory:
          description: The subcategory that further classifies the security issue. Applicable to `IAC` rules only.
          allOf:
          - "$ref": "#/components/schemas/CustomRuleIacSubCategory"
        description:
          type: string
          description: A human-readable explanation of what the rule detects and why it matters.
        labels:
          items:
            type: string
          type: array
          description: User-defined labels to assign to the rule for organization and filtering.
        clonedFromRuleId:
          type: string
          description: The unique identifier of the rule this rule was cloned from, if applicable.
      required:
      - name
      - severity
      - scanner
      - frameworks
      - category
      type: object
      additionalProperties: false
    Severity:
      description: |-
        The priority level assigned to findings detected by the rule.
        - `CRITICAL` — Highest priority. Requires immediate attention.
        - `HIGH` — High priority. Should be addressed promptly.
        - `MEDIUM` — Medium priority. Should be addressed in the near term.
        - `LOW` — Low priority. Address when resources allow.
        - `INFO` — Informational only. No immediate action required.
      enum:
      - CRITICAL
      - HIGH
      - MEDIUM
      - LOW
      - INFO
      type: string
    CustomRuleScanner:
      description: |-
        The scanner type supported for custom AppSec rules. Only IaC and Secrets scanners support custom rule creation.
        - `IAC` — Infrastructure as Code security scanner.
        - `SECRETS` — Secrets detection scanner.
      enum:
      - IAC
      - SECRETS
      type: string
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

## The Partial_CspmRule_ object

```yaml
components:
  schemas:
    Partial_CspmRule_:
      description: A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
      properties:
        id:
          type: string
          description: Unique identifier of the CSPM rule. Read-only in update requests.
        type:
          type: string
          description: The type classification of the CSPM rule.
        name:
          type: string
          description: The updated display name for the CSPM rule.
        severity:
          type: string
          description: 'The updated priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.'
        owner:
          type: string
          description: The updated owner of the CSPM rule.
        description:
          type: string
          description: The updated human-readable explanation of what the CSPM rule checks.
        enabled:
          type: boolean
          description: Whether the CSPM rule should be active. Set to `true` to enable or `false` to disable.
        deleted:
          type: boolean
          description: Whether the CSPM rule should be soft-deleted.
        systemDefault:
          type: boolean
          description: Indicates whether this is a system-provided rule. Read-only in update requests.
        assetTypes:
          items:
            type: string
          type: array
          description: The updated list of cloud asset types that this CSPM rule evaluates.
        providers:
          items:
            type: string
          type: array
          description: The updated list of cloud providers associated with this CSPM rule.
        labels:
          items:
            type: string
          type: array
          description: The updated list of user-defined labels for the CSPM rule.
        complianceMetadata:
          items:
            "$ref": "#/components/schemas/Record_string.unknown_"
          type: array
          description: The updated compliance framework metadata for the CSPM rule.
        metadata:
          description: The updated key-value metadata for the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        query:
          description: The updated query definition for the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        version:
          type: string
          description: The updated version identifier of the CSPM rule definition.
        lastModifiedBy:
          type: string
          description: The username of the user who last modified this CSPM rule. Read-only in update requests.
    Record_string.unknown_:
      properties: {}
      additionalProperties: {}
      type: object
      description: A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
```

## The Partial_Omit_ModifyRuleParams.cspmRuleId__ object

```yaml
components:
  schemas:
    Partial_Omit_ModifyRuleParams.cspmRuleId__:
      description: A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
      properties:
        labels:
          items:
            type: string
          type: array
          description: The updated list of user-defined labels for the AppSec rule.
```

