# Unified Rules

Path: Cortex XSIAM APIs > Unified Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/unified-rules/unified-rules
Part: 7 of 9
```yaml
security: []
paths:
  "/public_api/appsec/v1/unified-rules/{ruleId}":
    put:
      operationId: UpdateUnifiedRule
      summary: Update a unified rule
      description: "Updates one or both rules in a unified rule pair in a single request.\n\nYou can update only the AppSec rule, only the Cloud Security (CSPM) rule, or both simultaneously by including the respective rule object in the request body. Include only the fields you want to change — omitted fields are left unchanged.\n\nThe `ruleId` path parameter is the **AppSec rule ID**. You can retrieve this value from the `id` field in the response of [List unified rules](#operation/ListUnifiedRules).\n\n**Partial failure handling:** If one update succeeds and the other fails, the endpoint returns a `207 Multi-Status` response with per-rule status details indicating which update succeeded and which failed.\n\n> **Note:** The `cspmRuleId` field on the AppSec rule cannot be changed through this endpoint. The CSPM link is managed by the unified rule system.\n\n**Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Some APIs also require the AppSec add-on. "
      tags:
      - Unified Rules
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
      - in: path
        name: ruleId
        required: true
        description: The unique identifier of the unified rule to update. This is the **AppSec rule ID**, which serves as the primary identifier for the unified rule pair. You can retrieve this value from the `id` field in the response of [List unified rules](#operation/ListUnifiedRules).
        schema:
          type: string
      requestBody:
        required: true
        description: The fields to update on the CSPM rule, the AppSec rule, or both. Include only the rule objects and fields you want to change.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdateUnifiedRuleRequest"
      responses:
        '200':
          description: Ok. Both rules were updated successfully. Returns the updated unified rule pair.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicUnifiedRuleResponse"
components:
  schemas:
    UpdateUnifiedRuleRequest:
      description: The request body for updating a unified rule pair. Include only the rule object or fields you want to update. You can update the CSPM rule, the AppSec rule, or both in a single request.
      properties:
        cspm:
          description: The fields to update on the CSPM rule. Include only the fields you want to change.
          allOf:
          - "$ref": "#/components/schemas/Partial_CspmRule_"
        appsec:
          description: The fields to update on the AppSec rule. Include only the fields you want to change.
          allOf:
          - "$ref": "#/components/schemas/Partial_Omit_ModifyRuleParams.cspmRuleId__"
      type: object
      additionalProperties: false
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
    Partial_Omit_ModifyRuleParams.cspmRuleId__:
      description: A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
      properties:
        labels:
          items:
            type: string
          type: array
          description: The updated list of user-defined labels for the AppSec rule.
    PublicUnifiedRuleResponse:
      description: Represents a unified rule pair containing both the linked AppSec and CSPM rule objects.
      type: object
      additionalProperties: false
      properties:
        id:
          type: string
          description: The primary identifier of the unified rule pair. This is always the **AppSec rule ID**. Use this value for all subsequent GET, PUT, and DELETE operations on this unified rule.
        appsec:
          "$ref": "#/components/schemas/PublicDetectionRule"
        cspm:
          "$ref": "#/components/schemas/CspmRule"
        warnings:
          type: array
          description: A list of non-fatal warning messages generated during the operation (for example, partial data availability from a downstream service).
          items:
            type: string
    PublicDetectionRule:
      description: Represents an AppSec detection rule that identifies security issues in code, IaC configurations, secrets, or CI/CD pipelines.
      type: object
      additionalProperties: false
      properties:
        category:
          type: string
          description: The security category of the rule.
        cloudProvider:
          allOf:
          - "$ref": "#/components/schemas/CloudProvider"
          nullable: true
          description: The cloud provider associated with this rule.
        createdAt:
          type: string
          format: date-time
          description: The date and time when the rule was created, in ISO 8601 format.
        cspmRuleId:
          type: string
          description: The unique identifier of the linked CSPM rule. Present when this AppSec rule is part of a unified rule pair.
          nullable: true
        description:
          type: string
          description: A human-readable explanation of what the rule detects and why it matters.
        detectionMethod:
          type: string
          description: The detection method used by the rule (for example, `IaC Security`, `Secrets Security`).
        domain:
          type: string
          description: The security domain the rule belongs to (for example, `POSTURE`, `APPLICATION`).
        findingTypeId:
          type: number
          format: double
          description: The numeric identifier of the finding type associated with this rule.
        frameworks:
          type: array
          description: The list of IaC frameworks or languages this rule applies to, along with their detection definitions.
          nullable: true
          items:
            "$ref": "#/components/schemas/RuleFramework"
        id:
          type: string
          description: Unique identifier of the AppSec detection rule.
        isCustom:
          type: boolean
          description: Indicates whether this is a custom user-created rule (`true`) or a system-provided out-of-the-box rule (`false`).
        isEnabled:
          type: boolean
          description: Indicates whether the rule is currently active. When `true`, the rule is enabled.
        labels:
          type: array
          description: User-defined labels assigned to the rule for organization and filtering.
          items:
            type: string
        name:
          type: string
          description: Name of the AppSec rule.
        owner:
          type: string
          description: The team or system that owns and maintains this rule.
        scanner:
          "$ref": "#/components/schemas/Scanner"
        severity:
          "$ref": "#/components/schemas/Severity"
        subCategory:
          type: string
          description: The subcategory that further classifies the type of security issue within the rule's category.
        updatedAt:
          type: string
          format: date-time
          description: The date and time when the rule was last updated, in ISO 8601 format.
        findingCategory:
          "$ref": "#/components/schemas/FindingCategory"
        findingDocs:
          type: string
          description: A URL or reference to documentation describing the finding type and remediation guidance.
        cspmTypeId:
          type: number
          format: double
          description: The numeric type identifier of the linked CSPM rule.
          nullable: true
        complianceStandards:
          type: array
          description: The compliance standards and controls that this rule maps to.
          items:
            "$ref": "#/components/schemas/ComplianceStandard"
        mitreTactics:
          type: array
          description: The MITRE ATT&CK tactics associated with the threat this rule detects.
          nullable: true
          items:
            type: string
        mitreTechniques:
          type: array
          description: The MITRE ATT&CK techniques associated with the threat this rule detects.
          nullable: true
          items:
            type: string
        shortDescription:
          type: string
          description: A brief one-line summary of what the rule detects.
          nullable: true
        locationInDeliveryChain:
          allOf:
          - "$ref": "#/components/schemas/LocationInDeliveryChain"
          nullable: true
          description: The SDLC stage where this rule applies.
        clonedFrom:
          type: string
          description: The name of the original rule that this rule was cloned from, if applicable.
        scannerRuleId:
          type: string
          description: The unique identifier of the rule within the scanner system.
        clonedFromRuleId:
          type: string
          description: The unique identifier of the original rule that this rule was cloned from, if applicable.
        docLink:
          type: string
          deprecated: true
          description: Deprecated. A URL linking to the rule's documentation. Use `findingDocs` instead.
          nullable: true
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
    CspmRule:
      description: Represents Cloud Security rule that detects misconfigurations in deployed cloud infrastructure at runtime.
      type: object
      additionalProperties: false
      properties:
        id:
          type: string
          description: Unique identifier of the CSPM rule.
        type:
          type: string
          description: The type classification of the CSPM rule (for example, `Config` or `Network`).
        name:
          type: string
          description: Human-readable display name of the CSPM rule.
        severity:
          type: string
          description: 'The priority level assigned to findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.'
        owner:
          type: string
          description: The team or system that owns and maintains this CSPM rule.
        description:
          type: string
          description: A human-readable explanation of what the CSPM rule checks and why it matters.
        enabled:
          type: boolean
          description: Indicates whether the CSPM rule is currently active. When `true`, the rule is enabled.
        deleted:
          type: boolean
          description: Indicates whether the CSPM rule has been soft-deleted. When `true`, the rule is no longer active but its record is retained.
        systemDefault:
          type: boolean
          description: Indicates whether this is a system-provided out-of-the-box rule (`true`) or a custom user-created rule (`false`).
        assetTypes:
          type: array
          description: The list of cloud asset types that this CSPM rule evaluates (for example, `aws_s3_bucket`).
          items:
            type: string
        providers:
          type: array
          description: The cloud providers associated with this CSPM rule (for example, `AWS`, `Azure`, `GCP`).
          items:
            type: string
        labels:
          type: array
          description: User-defined labels assigned to the CSPM rule for organization and filtering.
          items:
            type: string
        complianceMetadata:
          type: array
          description: Compliance framework metadata associated with this rule, such as control IDs and standard names.
          items:
            "$ref": "#/components/schemas/Record_string.unknown_"
        metadata:
          description: Additional key-value metadata associated with the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        query:
          description: The query definition used by the CSPM rule to evaluate cloud resources.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        version:
          type: string
          description: The version identifier of the CSPM rule definition.
        lastModifiedBy:
          type: string
          description: The username or identifier of the user who last modified this CSPM rule.
```
