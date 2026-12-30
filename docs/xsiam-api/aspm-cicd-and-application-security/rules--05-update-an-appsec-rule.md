# Rules

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/rules
Part: 5 of 6
## Update an AppSec rule

> Update an existing Application Security rule. If it's an out-of-the-box rule, the only modification you can make is to add labels. For custom rules, you can modify all of the fields.\
> \
> **Note:** To customize an out-of-the-box rule, you can create a custom rule by cloning the existing one. This allows you to make changes to the original rule according to your requirements.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/rules/{ruleId}":
    patch:
      tags:
      - Rules
      summary: Update an AppSec rule
      description: |-
        Update an existing Application Security rule. If it's an out-of-the-box rule, the only modification you can make is to add labels. For custom rules, you can modify all of the fields.

        **Note:** To customize an out-of-the-box rule, you can create a custom rule by cloning the existing one. This allows you to make changes to the original rule according to your requirements.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      operationId: ModifyRule
      parameters:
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
      - name: ruleId
        description: Unique identifier of the Application Security rule
        in: path
        required: true
        schema:
          type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              anyOf:
              - "$ref": "#/components/schemas/CreateOrModifyCustomRuleRequestParams"
              - "$ref": "#/components/schemas/ModifyRuleParams"
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ModifyRuleResponseObject"
components:
  schemas:
    CreateOrModifyCustomRuleRequestParams:
      type: object
      title: CreateOrModifyCustomRuleRequestParams
      description: Define the Application Security custom rule. The `category` option should match your selection for `scanner`.
      additionalProperties: false
      required:
      - name
      - severity
      - scanner
      - frameworks
      - category
      - subCategory
      properties:
        name:
          type: string
          description: A unique name for the Appsec rule.
        description:
          type: string
          description: Description of the rule
        severity:
          "$ref": "#/components/schemas/Severity"
        labels:
          type: array
          description: Labels to be assigned to the rule
          items:
            type: string
        scanner:
          "$ref": "#/components/schemas/CustomRuleScanner"
        frameworks:
          "$ref": "#/components/schemas/FrameworkRequestParams"
        category:
          anyOf:
          - "$ref": "#/components/schemas/CustomRuleIacCategory"
          - "$ref": "#/components/schemas/CustomRuleSecretsCategory"
        subCategory:
          "$ref": "#/components/schemas/CustomRuleIacSubCategory"
        cspmRuleId:
          type: string
          description: The unique identifier of the Cloud Security rule to which the custom Application Security rule will be mapped. Applicable only when `scanner` is set to `IAC`.
          nullable: true
        clonedFromRuleId:
          type: string
          description: Optional. ID of the source rule from which this rule was cloned. This field is present only for cloned rules.
          nullable: true
    Severity:
      type: string
      enum:
      - CRITICAL
      - HIGH
      - LOW
      - MEDIUM
      title: Severity
      description: Severity level of the rule
    CustomRuleScanner:
      title: CustomRuleScanner
      description: The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
      enum:
      - IAC
      - SECRETS
      type: string
    FrameworkRequestParams:
      type: object
      title: FrameworkRequestParams
      additionalProperties: false
      required:
      - name
      - definition
      properties:
        name:
          "$ref": "#/components/schemas/FrameworkName"
        definition:
          type: string
          description: |
            The rule definition

            IaC example:
            `definition:\n cond_type: attribute\n resource_types:\n - aws_s3_bucket_public_access_block\n attribute: block_public_acls\n operator: equals\n value: false`

            Secrets example:
            `definition:\n cond_type: secrets\n value: AIza[0-9A-Za-z-_]{35}`
          nullable: true
        definitionLink:
          type: string
          description: "**http** link to the definition documentation."
          nullable: true
        remediationDescription:
          type: string
          description: |-
            The remediation steps that will appear on the Appsec rule's findings.

            IaC Example: Set block_public_acls to true in aws_s3_bucket_public_access_block resource

            Secrets Example: Revoke the GCP API key immediately through the Google Cloud Console.
          nullable: true
    FrameworkName:
      type: string
      enum:
      - ARM
      - BICEP
      - CLOUDFORMATION
      - KUBERNETES
      - TERRAFORM
      title: FrameworkName
      description: Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
    CustomRuleIacCategory:
      type: string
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
      title: CustomRuleIacCategory
      description: Custom rule IaC category. Applicable only when `scanner` is set to `IAC`.
    CustomRuleSecretsCategory:
      type: string
      enum:
      - API_KEYS
      - DATABASE_CREDENTIALS
      - ENCRYPTION_KEYS
      - CLOUD_SERVICE_PROVIDER_KEYS
      - SSH_KEYS
      - ENVIRONMENT_VARIABLES
      - SENSITIVE_TOKENS
      - THIRD_PARTY_SERVICES
      title: CustomRuleSecretsCategory
      description: Custom rule secret category. Applicable only when `scanner` is set to `SECRETS`.
    CustomRuleIacSubCategory:
      type: string
      enum:
      - GUARDRAILS
      - RISKY_MODELS
      - PUBLIC_EXPOSURE
      - PERMISSIONS
      - ENCRYPTION
      - RETENTION
      - FORMATS
      - DISABLED_OR_MISSING
      - UNDER_USE
      - NETWORK_POLICIES
      - ACCESS_CONTROL
      - LOGGING_AND_MONITORING
      - RESOURCE_MANAGEMENT
      - NATIVE_SECURITY_CONTROLS
      - MANAGEMENT_SERVICES_EXPOSURE
      - OVERPROVISIONED
      - STARTUP_SCRIPT_LEAKS
      - DEFAULT_CREDENTIALS_OR_AUTH
      - UNSANCTIONED_RESOURCE_OR_TYPE
      - BACKUPS
      - VERSIONING
      - REPLICATION
      - ALERTING
      - REDUNDANCY
      - ADMIN_INTERFACES
      - DATABASE_ENDPOINTS
      - STORAGE_BUCKETS
      - APIS
      - SENSITIVE_PORTS
      - LOAD_BALANCING
      - INGRESS_CONTROLS
      - EGRESS_CONTROLS
      - ENCRYPTION_AND_PROTOCOLS
      - VPC_VCN_VNET
      - FLOW_LOGS
      - TAGS_AND_METADATA
      - RESOURCE_HEALTH
      - PERFORMANCE_MONITORING
      - ALERTING_AND_NOTIFICATIONS
      - UNINTEGRATED
      - STORAGE
      - OVERLY_PERMISSIVE
      - UNUSED
      - CREDENTIAL_EXPOSURE
      - MFA
      - ROLE_SEPARATION
      - SHARED
      - EXPIRED_KEY_CONTROLS
      - AUTHENTICATION_POLICIES
      title: CustomRuleIacSubCategory
      description: |-
        Custom rule subcategory. The supported values depend on the selected category. Refer to the following table for the valid subcategories for each category.

        Note: This field is applicable only when `scanner` is set to `IAC`.

        ## Category and Subcategory Table for IaC Scanner

        | Category | Subcategory |
        |----------|-------------|
        | AI and Machine Learning (`AI_ML`) | Guardrails (`GUARDRAILS`) |
        | AI and Machine Learning (`AI_ML`) | Risky models (`RISKY_MODELS`) |
        | AI and Machine Learning (`AI_ML`) | Public Exposure (`PUBLIC_EXPOSURE`) |
        | AI and Machine Learning (`AI_ML`) | Permissions (`PERMISSIONS`) |
        | Logging (`LOGGING`) | Encryption (`ENCRYPTION`) |
        | Logging (`LOGGING`) | Permissions (`PERMISSIONS`) |
        | Logging (`LOGGING`) | Retention (`RETENTION`) |
        | Logging (`LOGGING`) | Formats (`FORMATS`) |
        | Logging (`LOGGING`) | Disabled or missing (`DISABLED_OR_MISSING`) |
        | Logging (`LOGGING`) | Public Exposure (`PUBLIC_EXPOSURE`) |
        | Logging (`LOGGING`) | Under Use (`UNDER_USE`) |
        | Kubernetes (`KUBERNETES`) | Network Policies (`NETWORK_POLICIES`) |
        | Kubernetes (`KUBERNETES`) | Access Control (`ACCESS_CONTROL`) |
        | Kubernetes (`KUBERNETES`) | Logging and Monitoring (`LOGGING_AND_MONITORING`) |
        | Kubernetes (`KUBERNETES`) | Resource Management (`RESOURCE_MANAGEMENT`) |
        | Kubernetes (`KUBERNETES`) | Native Security Controls (`NATIVE_SECURITY_CONTROLS`) |
        | Kubernetes (`KUBERNETES`) | Management Services Exposure (`MANAGEMENT_SERVICES_EXPOSURE`) |
        | Compute (`COMPUTE`) | Overprovisioned (`OVERPROVISIONED`) |
        | Compute (`COMPUTE`) | Startup Script Leaks (`STARTUP_SCRIPT_LEAKS`) |
        | Compute (`COMPUTE`) | Default Credentials or Auth (`DEFAULT_CREDENTIALS_OR_AUTH`) |
        | Compute (`COMPUTE`) | Unsanctioned Resource or Type (`UNSANCTIONED_RESOURCE_OR_TYPE`) |
        | Storage (`STORAGE`) | Encryption (`ENCRYPTION`) |
        | Storage (`STORAGE`) | Permissions (`PERMISSIONS`) |
        | Storage (`STORAGE`) | Backups (`BACKUPS`) |
        | Storage (`STORAGE`) | Versioning (`VERSIONING`) |
        | Storage (`STORAGE`) | Replication (`REPLICATION`) |
        | Storage (`STORAGE`) | Alerting (`ALERTING`) |
        | Storage (`STORAGE`) | Redundancy (`REDUNDANCY`) |
        | Public (`PUBLIC`) | Admin Interfaces (`ADMIN_INTERFACES`) |
        | Public (`PUBLIC`) | Database Endpoints (`DATABASE_ENDPOINTS`) |
        | Public (`PUBLIC`) | Storage Buckets (`STORAGE_BUCKETS`) |
        | Public (`PUBLIC`) | APIs (`APIS`) |
        | Public (`PUBLIC`) | Sensitive Ports (`SENSITIVE_PORTS`) |
        | Networking (`NETWORKING`) | Load Balancing (`LOAD_BALANCING`) |
        | Networking (`NETWORKING`) | Ingress Controls (`INGRESS_CONTROLS`) |
        | Networking (`NETWORKING`) | Egress Controls (`EGRESS_CONTROLS`) |
        | Networking (`NETWORKING`) | Encryption and Protocols (`ENCRYPTION_AND_PROTOCOLS`) |
        | Networking (`NETWORKING`) | VPC/VCN/VNET (`VPC_VCN_VNET`) |
        | Networking (`NETWORKING`) | Flow Logs (`FLOW_LOGS`) |
        | Monitoring (`MONITORING`) | Tags and metadata (`TAGS_AND_METADATA`) |
        | Monitoring (`MONITORING`) | Resource Health (`RESOURCE_HEALTH`) |
        | Monitoring (`MONITORING`) | Performance Monitoring (`PERFORMANCE_MONITORING`) |
        | Monitoring (`MONITORING`) | Alerting and Notifications (`ALERTING_AND_NOTIFICATIONS`) |
        | Monitoring (`MONITORING`) | Unintegrated (`UNINTEGRATED`) |
        | Monitoring (`MONITORING`) | Storage (`STORAGE`) |
        | IAM (`IAM`) | Overly Permissive (`OVERLY_PERMISSIVE`) |
        | IAM (`IAM`) | Unused (`UNUSED`) |
        | IAM (`IAM`) | Credential Exposure (`CREDENTIAL_EXPOSURE`) |
        | IAM (`IAM`) | MFA (`MFA`) |
        | IAM (`IAM`) | Role Separation (`ROLE_SEPARATION`) |
        | IAM (`IAM`) | Shared (`SHARED`) |
        | IAM (`IAM`) | Expired Key Controls (`EXPIRED_KEY_CONTROLS`) |
        | IAM (`IAM`) | Authentication Policies (`AUTHENTICATION_POLICIES`) |
    ModifyRuleParams:
      type: object
      title: ModifyRuleParams
      additionalProperties: false
      properties:
        labels:
          type: array
          description: List of rule labels
          items:
            type: string
      required:
      - labels
    ModifyRuleResponseObject:
      type: object
      title: ModifyRuleResponseObject
      description: Updated details of the modified Application Security rule
      properties:
        rule:
          "$ref": "#/components/schemas/DetectionRule"
    DetectionRule:
      type: object
      title: DetectionRule
      description: Details of the Application Security rule
      properties:
        category:
          type: string
          description: Custom Appsec rule category.
        cloudProvider:
          "$ref": "#/components/schemas/CloudProvider"
        createdAt:
          type: string
          format: date-time
          description: The timestamp when the AppSec rule was created.
        description:
          type: string
          description: The rule description.
        shortDescription:
          type: string
          description: A brief summary of the rule. If not provided, this field is null.
          nullable: true
        detectionMethod:
          type: string
          description: Security scanner used to detect findings for this rule.
        docLink:
          type: string
          description: A URL linking to the relevant Cortex Cloud documentation page.
        domain:
          type: string
          description: The domain associated with the rule.
        findingCategory:
          "$ref": "#/components/schemas/FindingCategory"
        findingDocs:
          type: string
        findingTypeId:
          type: number
          format: double
          description: 'The numeric identifier of the finding type associated with this rule. '
        findingTypeName:
          type: string
          description: Display name of the finding type associated with this rule. Matches the rule `name` for custom rules.
        frameworks:
          type: array
          items:
            "$ref": "#/components/schemas/Frameworks"
        id:
          type: string
          description: Unique identifier of the AppSec rule.
        isCustom:
          type: boolean
          description: Indicates whether the rule is a custom rule created by the user (true) or an out-of-the-box rule (false).
        isEnabled:
          type: boolean
          description: Indicates whether the rule is currently active and will generate findings during scans.
        labels:
          type: array
          description: Labels assigned to the rule.
          items:
            type: string
        updatedAt:
          type: string
          format: date-time
          description: The timestamp when the AppSec rule was last modified.
        mitreTactics:
          type: array
          description: The MITRE ATT&CK tactic identifiers associated with this rule. Returns an empty array if no tactics are mapped.
          nullable: true
          items:
            type: string
        mitreTechniques:
          type: array
          description: The MITRE ATT&CK technique identifiers associated with this rule. Returns an empty array if no techniques are mapped.
          nullable: true
          items:
            type: string
        name:
          type: string
          description: Name of the Appsec rule.
        owner:
          type: string
          description: The internal service owner of the rule.
        scanner:
          "$ref": "#/components/schemas/Scanner"
        severity:
          "$ref": "#/components/schemas/Severity"
        subCategory:
          type: string
          description: Custom rule subcategory.
        complianceStandards:
          "$ref": "#/components/schemas/ComplianceStandard"
        cspmRuleId:
          type: string
          description: The ID of the mapped Cloud Security rule. When set, findings from this AppSec rule are correlated with the corresponding Cloud Security rule. Returns `null` if no rule is mapped.
          nullable: true
        cspmTypeId:
          type: number
          description: The numeric type identifier of the mapped Cloud Security rule. Returned only when the AppSec rule is linked to a rule via `cspmRuleId`.
          nullable: true
    CloudProvider:
      type: string
      enum:
      - ALIBABA_CLOUD
      - AWS
      - Azure
      - GCP
      - IBM
      - ORACLE
      - OTHER
      description: The cloud provider associated with the rule. If the rule is not cloud-provider-specific, this field is null.
    FindingCategory:
      type: string
      enum:
      - Code
      - Configuration
      - Data
      - Vulnerability
      description: Category of findings this rule generates.
    Frameworks:
      type: object
      properties:
        frameworkDetails:
          nullable: true
          allOf:
          - "$ref": "#/components/schemas/FrameworkDetails"
      description: 'Framework objects containing the rule definition and remediation details for each supported IaC framework or secrets detection framework. '
    FrameworkDetails:
      type: object
      properties:
        definition:
          type: string
          description: The rule definition.
          nullable: true
        definition_link:
          type: string
          description: "**http** link to the definition documentation."
          nullable: true
        name:
          "$ref": "#/components/schemas/FrameworkName"
        remediation_description:
          type: string
          description: The remediation steps that will appear on the Appsec rule's findings.
          nullable: true
        remediation_ids:
          type: array
          description: The IDs of related remediation resources.
          nullable: true
          items:
            type: string
        resource_types:
          type: array
          description: The resource types associated with the rule.
          nullable: true
          items:
            type: string
    Scanner:
      type: string
      enum:
      - CICD
      - IAC
      - SCA
      - SECRETS
      description: The scanner type used by this rule to detect security issues.
    ComplianceStandard:
      type: object
      additionalProperties: false
      description: An array of compliance standards associated with this rule.
      properties:
        standardName:
          type: string
          description: 'The name of the compliance framework or standard that this rule is mapped to. '
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/Control"
    Control:
      type: object
      additionalProperties: false
      description: 'An array of individual controls within the compliance standard that this rule satisfies. '
      required:
      - controlName
      - controlDefinition
      properties:
        controlName:
          type: string
          description: The name or identifier of the compliance control.
        controlDefinition:
          type: string
          description: 'A description of what the compliance control requires or validates. '
```

