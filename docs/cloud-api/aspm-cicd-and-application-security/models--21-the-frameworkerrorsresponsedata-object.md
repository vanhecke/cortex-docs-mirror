# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 21 of 31
## The FrameworkErrorsResponseData object

```yaml
components:
  schemas:
    FrameworkErrorsResponseData:
      type: object
      title: FrameworkErrorsResponseData
      additionalProperties: false
      properties:
        framework:
          "$ref": "#/components/schemas/FrameworkName"
        errors:
          type: array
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

## The ModifyRuleParams object

```yaml
components:
  schemas:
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
```

## The ModifyRuleResponseObject object

```yaml
components:
  schemas:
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

## The GetLabelsResponse object

```yaml
components:
  schemas:
    GetLabelsResponse:
      type: object
      title: GetLabelsResponse
      description: A list of labels
      additionalProperties: false
      properties:
        labels:
          type: array
          items:
            type: string
```

## The ValidateCodeResponse object

```yaml
components:
  schemas:
    ValidateCodeResponse:
      anyOf:
      - properties:
          frameworksErrors:
            type: array
            items:
              "$ref": "#/components/schemas/FrameworkErrorsResponseData"
      - properties:
          isValid:
            type: boolean
      type: object
    FrameworkErrorsResponseData:
      type: object
      title: FrameworkErrorsResponseData
      additionalProperties: false
      properties:
        framework:
          "$ref": "#/components/schemas/FrameworkName"
        errors:
          type: array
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

## The IntegrationType object

```yaml
components:
  schemas:
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
```

## The Omit_Repository.assetId_ object

```yaml
components:
  schemas:
    Omit_Repository.assetId_:
      "$ref": "#/components/schemas/Pick_Repository.Exclude_keyofRepository.assetId__"
    Pick_Repository.Exclude_keyofRepository.assetId__:
      type: object
      title: RepositoryResponse
      properties:
        name:
          type: string
          description: The name of the repository in the version control system (VCS)
        description:
          type: string
          description: Description describing the repository
        creationDate:
          type: string
        defaultBranch:
          type: string
        diskSize:
          type: number
          format: double
        externalId:
          type: string
        id:
          type: string
          description: Repository ID
        integrationId:
          type: string
        isArchived:
          type: boolean
          description: Whether the repository is archived
        isBillable:
          type: boolean
          description: Whether the repository is billable
        isForked:
          type: boolean
          description: Whether the repository is forked
        isPublic:
          type: boolean
          description: Whether the repository is public
        isSelected:
          type: boolean
          description: Whether the repository is selected
        lastScanDate:
          type: string
        observationTime:
          type: number
          format: double
          description: The date the repository was last updated
        organizationId:
          type: string
        owner:
          type: string
          description: Repository owner
        projectId:
          type: string
        scanConfiguration:
          "$ref": "#/components/schemas/ScanConfiguration"
        scannedBranch:
          type: string
        scannedBranches:
          type: array
          items:
            "$ref": "#/components/schemas/Branch"
        source:
          "$ref": "#/components/schemas/IntegrationType"
        status:
          "$ref": "#/components/schemas/RepositoryStatus"
        url:
          type: string
          description: URL of the repository
    ScanConfiguration:
      type: object
      title: ScanConfiguration
      description: The configuration of an Application Security code scanner
      additionalProperties: false
      properties:
        excludedPaths:
          type: array
          items:
            type: string
        prScanning:
          "$ref": "#/components/schemas/PRScanning"
        scanners:
          "$ref": "#/components/schemas/ScannerTypes"
        taggingBot:
          "$ref": "#/components/schemas/TaggingBot"
    PRScanning:
      type: object
      description: Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
      additionalProperties: false
      properties:
        blockOnError:
          type: boolean
        isEnabled:
          type: boolean
          description: Indicates whether the PR scan is enabled
      required:
      - blockOnError
      - isEnabled
    ScannerTypes:
      type: object
      title: ScannerTypes
      description: 'Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans'
      additionalProperties: false
      properties:
        GIT_HISTORY:
          "$ref": "#/components/schemas/ScannerConfig"
        IAC:
          "$ref": "#/components/schemas/ScannerConfig"
        SCA:
          "$ref": "#/components/schemas/ScannerConfig"
        SECRETS:
          "$ref": "#/components/schemas/ScannerConfig"
      required:
      - GIT_HISTORY
      - IAC
      - SCA
      - SECRETS
    ScannerConfig:
      type: object
      title: ScannerConfig
      description: Scanner configuration
      additionalProperties: false
      properties:
        isEnabled:
          type: boolean
          description: Indicates whether this scanner is enabled
        scanOptions:
          type: object
          additionalProperties:
            type: boolean
      required:
      - isEnabled
    TaggingBot:
      type: object
      additionalProperties: false
      properties:
        tagModuleBlocks:
          type: boolean
        tagResourceBlocks:
          type: boolean
      required:
      - tagModuleBlocks
      - tagResourceBlocks
    Branch:
      type: object
      additionalProperties: false
      properties:
        diskSize:
          type: number
          format: double
        firstScanDate:
          type: string
          description: Timestamp of the first scan performed
        id:
          type: string
          description: Branch ID
        isPrimary:
          type: boolean
          description: Indicates whether or not the branch is the primary branch
        lastApiCallDate:
          type: string
        lastCloneDate:
          type: string
        lastCloneSha:
          type: string
        lastScanDate:
          type: string
          description: Timestamp of the last scan execution
        name:
          type: string
          description: Branch name
        repositoryId:
          type: string
          description: Repository ID
    IntegrationType:
      type: string
      enum:
      - COLLECTOR
      title: IntegrationType
      description: 'Type of the data source instance, indicating the external system it connects to. '
    RepositoryStatus:
      type: object
      additionalProperties:
        "$ref": "#/components/schemas/RepositoryStatusDetails"
      properties:
        apiRead:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        apiWrite:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        clone:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        connection:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        webhookSubscription:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
        token:
          "$ref": "#/components/schemas/RepositoryStatusDetails"
      required:
      - apiRead
      - apiWrite
      - clone
      - connection
      - webhookSubscription
      - token
    RepositoryStatusDetails:
      type: object
      additionalProperties: false
      properties:
        reason:
          type: string
        status:
          "$ref": "#/components/schemas/StatusValue"
      required:
      - status
    StatusValue:
      type: string
      enum:
      - INVALID
      - VALID
```

