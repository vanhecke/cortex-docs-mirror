# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 18 of 31
## The CortexCondition object

```yaml
components:
  schemas:
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
```

## The PolicyCondition object

```yaml
components:
  schemas:
    PolicyCondition:
      type: object
      title: PolicyCondition
      description: "Defines the specific criteria (conditions) that will trigger the policy. You can combine multiple conditions to create complex rules for when the policy should be applied. If you combine multiple `Finding Type` values using `OR`, only the common fields across those types will be valid.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Selecting `Finding Type` determines which condition fields you can configure. Each `Finding Type` supports a specific set of condition fields. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the condition filter should match. To see which fields are allowed for each type, see the [Supported Condition Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-condition-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
```

## The PolicyScope object

```yaml
components:
  schemas:
    PolicyScope:
      type: object
      title: PolicyScope
      description: "Defines the type of assets to be evaluated by the policy (the scope). You can combine multiple conditions to create complex rules for when the policy should be applied.\n\n**Note:** \n* When used in `AND`, all conditions within this array must be met. \n* When used in `OR`, at least one condition within this array must be met.\n* Cannot be used if `assetGroupIds` are set.\n\nFor the list of available scope fields, see the [Supported Scope Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table."
      additionalProperties: false
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the field the matching criteria filter should match. To see which fields are allowed for each type, see the [Supported Scope Fields](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/appsec-papi-tables#supported-scope-fields-for-creating-appsec-policies) table.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: Value that the condition filter must match. The type of this field will differ depending on the `SEARCH_FIELD` that you specified.
          anyOf:
          - type: boolean
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
    CortexCondition:
      type: object
      title: CortexCondition
      description: 'Condition or scope filter for the policy. '
      additionalProperties: false
      properties:
        SEARCH_FIELD:
          type: string
          description: Field the condition filter matches.
        SEARCH_TYPE:
          "$ref": "#/components/schemas/ConditionOperators"
        SEARCH_VALUE:
          description: The value compared against. The type of this field will differ depending on the `SEARCH_FIELD` that was specified.
          anyOf:
          - type: boolean
          - "$ref": "#/components/schemas/ConditionValue"
          - type: number
            format: double
          - type: string
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/CortexCondition"
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
```

## The ConditionOperators object

```yaml
components:
  schemas:
    ConditionOperators:
      type: string
      enum:
      - ARRAY_CONTAINS
      - ARRAY_NOT_CONTAINS
      - CONTAINS
      - CONTAINS_IN_LIST
      - EQ
      - GT
      - GTE
      - IN
      - JSON_WILDCARD
      - JSON_WILDCARD_NOT
      - LTE
      - LT
      - NCONTAINS
      - NEQ
      - NIN
      - NOT_CONTAINS_IN_LIST
      - RANGE
      - RELATIVE_TIMESTAMP
      - STARTS_WITH
      - WILDCARD
      - WILDCARD_NOT
      - withinGracePeriod
      title: ConditionOperators
      description: Condition operator for this filter.
```

## The Scanner object

```yaml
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
```

## The Severity object

```yaml
components:
  schemas:
    Severity:
      type: string
      enum:
      - CRITICAL
      - HIGH
      - LOW
      - MEDIUM
      title: Severity
      description: Severity level of the rule
```

## The FrameworkName object

```yaml
components:
  schemas:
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

## The SortDirection object

```yaml
components:
  schemas:
    SortDirection:
      type: integer
      enum:
      - -1
      - 1
```

## The GetRulesResponseObject object

```yaml
components:
  schemas:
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

