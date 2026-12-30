# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 19 of 31
## The Control object

```yaml
components:
  schemas:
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

## The ComplianceStandard object

```yaml
components:
  schemas:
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

## The DetectionRule object

```yaml
components:
  schemas:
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

## The CloudProvider object

```yaml
components:
  schemas:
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
```

## The FindingCategory object

```yaml
components:
  schemas:
    FindingCategory:
      type: string
      enum:
      - Code
      - Configuration
      - Data
      - Vulnerability
      description: Category of findings this rule generates.
```

## The Frameworks object

```yaml
components:
  schemas:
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

## The FrameworkDetails object

```yaml
components:
  schemas:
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

