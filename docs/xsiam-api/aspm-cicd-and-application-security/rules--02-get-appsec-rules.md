# Rules

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/rules
Part: 2 of 6
## Get AppSec rules

> Get a paginated list of Application Security (AppSec) rules. Supports filtering by enabled state, custom flag, categories, sub-categories, cloud providers, scanners, severities, frameworks, and labels.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/rules":
    get:
      tags:
      - Rules
      summary: Get AppSec rules
      description: |-
        Get a paginated list of Application Security (AppSec) rules. Supports filtering by enabled state, custom flag, categories, sub-categories, cloud providers, scanners, severities, frameworks, and labels.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      operationId: GetRules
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
      - name: get-scanner-rule-id
        description: 'Unique identifier for a scanner rule. When set to `true`, the `scannerRuleId` field is included in each rule object returned in the response. If omitted or set to `false`, the `scannerRuleId` field is excluded from the response. '
        in: header
        required: false
        schema:
          type: boolean
      - name: enabled
        in: query
        description: Filter rules by their enabled state. Set to `true` to return only active rules, or `false` to return only disabled rules. If omitted, rules of both states are returned.
        required: false
        schema:
          type: boolean
      - name: isCustom
        in: query
        required: false
        schema:
          type: boolean
        description: Filter rules by type. Set to `true` to return only custom rules, or `false` to return only out-of-the-box rules. If omitted, both rule types are returned.
      - name: categories
        in: query
        deprecated: false
        allowEmptyValue: false
        explode: false
        schema:
          type: array
          items:
            type: string
            enum:
            - AI_ML
            - LOGGING
            - KUBERNETES
            - COMPUTE
            - STORAGE
            - PUBLIC
            - NETWORKING
            - MONITORING
            - IAM
            - API_KEYS
            - DATABASE_CREDENTIALS
            - ENCRYPTION_KEYS
            - CLOUD_SERVICE_PROVIDER_KEYS
            - SSH_KEYS
            - ENVIRONMENT_VARIABLES
            - SENSITIVE_TOKENS
            - THIRD_PARTY_SERVICES
        description: Custom AppSec rule category.
      - name: subCategories
        in: query
        schema:
          type: array
          items:
            type: string
        description: Filter rules by subcategory. Subcategories further classify the type of security issue within a category and are applicable to `IAC` rules only. The supported subcategory values depend on the selected categories filter. `CICD`, `SCA`, and `SECRETS` rules do not have subcategories and are retured with a `null` value.
      - name: cloudProviders
        in: query
        schema:
          type: array
          items:
            type: string
            enum:
            - ALIBABA_CLOUD
            - AWS
            - AZURE
            - GCP
            - IBM
            - ORACLE
            - OTHER
        description: 'Cloud provider associated with the rule. '
      - name: scanners
        in: query
        description: Filter rules by the type of security scanner used to detect findings.
        required: false
        schema:
          type: array
          items:
            type: string
            "$ref": "#/components/schemas/Scanner"
      - name: severities
        in: query
        description: The priority level assigned to findings identified by the rule
        required: false
        schema:
          type: array
          items:
            "$ref": "#/components/schemas/Severity"
      - name: frameworks
        in: query
        description: Filter rules by the IaC framework or language they apply to. Returns only rules that have a definition for at least one of the specified frameworks.
        required: false
        schema:
          type: array
          items:
            "$ref": "#/components/schemas/FrameworkName"
      - name: labels
        in: query
        description: Filter rules by one or more labels. Returns only rules that have all specified labels assigned.
        required: false
        schema:
          type: array
          items:
            type: string
      - name: offset
        description: The number of rules to skip before returning results. Used for pagination together with `limit`. Set to 0 to start from the first result.
        in: query
        required: false
        schema:
          type: number
          format: double
          default: 0
      - name: limit
        description: The maximum number of rules to return per page. Used for pagination together with `offset`.
        in: query
        required: false
        schema:
          type: number
          format: double
          default: 100
      - name: sortBy
        description: The field by which to sort the returned rules.
        in: query
        required: false
        schema:
          type: string
          enum:
          - created_at
          - name
          - labels
          default: name
      - name: sortOrder
        in: query
        required: false
        schema:
          "$ref": "#/components/schemas/SortDirection"
        description: The sort direction for the results. Use `1` for ascending order and `-1` for descending order.
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetRulesResponseObject"
components:
  schemas:
    Scanner:
      type: string
      enum:
      - CICD
      - IAC
      - SCA
      - SECRETS
      description: The scanner type used by this rule to detect security issues.
    Severity:
      type: string
      enum:
      - CRITICAL
      - HIGH
      - LOW
      - MEDIUM
      title: Severity
      description: Severity level of the rule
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
    SortDirection:
      type: integer
      enum:
      - -1
      - 1
    GetRulesResponseObject:
      type: object
      title: GetRulesResponseObject
      properties:
        offset:
          type: number
          description: The starting position of the current page of results.
        nextOffset:
          type: number
          description: The offset to use in the next request to retrieve the next page of results. Returns `null` if there are no more results.
          nullable: true
        rules:
          type: array
          items:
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

