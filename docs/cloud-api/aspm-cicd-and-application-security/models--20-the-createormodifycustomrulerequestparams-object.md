# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 20 of 31
## The CreateOrModifyCustomRuleRequestParams object

```yaml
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
```

## The CustomRuleScanner object

```yaml
components:
  schemas:
    CustomRuleScanner:
      title: CustomRuleScanner
      description: The type of security scanner used to detect findings of this rule. Choose any one of the scanners.
      enum:
      - IAC
      - SECRETS
      type: string
```

## The FrameworkRequestParams object

```yaml
components:
  schemas:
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
```

## The CustomRuleCategory object

```yaml
components:
  schemas:
    CustomRuleCategory:
      anyOf:
      - "$ref": "#/components/schemas/CustomRuleIacCategory"
      - "$ref": "#/components/schemas/CustomRuleSecretsCategory"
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
```

## The CustomRuleIacCategory object

```yaml
components:
  schemas:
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
```

## The CustomRuleSecretsCategory object

```yaml
components:
  schemas:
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
```

## The CustomRuleIacSubCategory object

```yaml
components:
  schemas:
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
```

