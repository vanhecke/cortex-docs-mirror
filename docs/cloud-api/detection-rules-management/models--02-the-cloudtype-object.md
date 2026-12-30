# Models

Path: Cortex Cloud APIs > Detection Rules Management > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/detection-rules-management/models
Part: 2 of 5
## The CloudType object

```yaml
components:
  schemas:
    CloudType:
      type: string
      enum:
      - all
      - aws
      - azure
      - gcp
      - alibaba_cloud
      - oci
      - other
      - ibm
```

## The ColumnDefinition object

```yaml
components:
  schemas:
    ColumnDefinition:
      type: object
      properties:
        FIELD_NAME:
          type: string
        FIELD_PRETTY_NAME:
          type: string
        DATA_TYPE:
          type: string
        COLUMN_TYPE:
          type: string
        IS_HIDDEN:
          type: boolean
        SORTABLE:
          type: boolean
        FILTERABLE:
          type: boolean
        FILTER_PARAMS:
          "$ref": "#/components/schemas/FilterParams"
        ORDER_POSITION:
          type: integer
          format: int32
        ALLOWED_FILTERS:
          type: array
          items:
            type: object
            additionalProperties: {}
        EXTRA_FIELDS:
          type: array
          items:
            type: object
            additionalProperties: {}
        FIELD_TITLE:
          type: object
          additionalProperties: {}
        ENABLES_COLUMNS:
          type: object
          additionalProperties: {}
        TOOLTIP:
          type: object
          additionalProperties: {}
        IS_MULTI_VALUE:
          type: boolean
        IS_JSON_VALUE:
          type: boolean
        HIGHLIGHT:
          type: object
          additionalProperties: {}
        DISABLE_TRANSLATE_ENUM:
          type: boolean
        AUTOCOMPLETE_SUPPORTED:
          type: boolean
        STACKING_VIEW_DEF:
          type: object
          additionalProperties: {}
        HISTOGRAM_SUPPORTED:
          type: boolean
    FilterParams:
      type: object
      properties:
        WILDCARD_FILTERABLE:
          type: boolean
        HIGHLIGHT_TYPEAHEAD:
          type: boolean
        EXPAND_TREE_ON_SEARCH:
          type: boolean
        IS_COUNTABLE:
          type: boolean
        ENUM_VALUES:
          type: array
          items:
            "$ref": "#/components/schemas/EnumValue"
    EnumValue:
      type: object
      properties:
        NAME:
          type: string
        PRETTY_NAME:
          type: string
```

## The ComplianceMetadata object

```yaml
components:
  schemas:
    ComplianceMetadata:
      type: object
      description: Compliance metadata object
      properties:
        standard_name:
          type: string
          description: Full name of the compliance standard
        control_id:
          type: string
          description: Compliance control identifier
        control_name:
          type: string
          description: Full name of the compliance control
```

## The ComplianceMetadata1 object

```yaml
components:
  schemas:
    ComplianceMetadata1:
      type: object
      description: Compliance metadata object
      properties:
        standard_name:
          type: string
          description: Full name of the compliance standard
        control_id:
          type: string
          description: Compliance control identifier
        control_name:
          type: string
          description: Full name of the compliance control
```

## The ComplianceMetadataRequest object

```yaml
components:
  schemas:
    ComplianceMetadataRequest:
      type: object
      description: Compliance metadata object
      required:
      - control_id
      properties:
        control_id:
          type: string
          description: Compliance control identifier
          pattern: "\\S"
```

## The ComplianceMetadataRequest1 object

```yaml
components:
  schemas:
    ComplianceMetadataRequest1:
      type: object
      description: Compliance metadata object
      properties:
        control_id:
          type: string
          description: Compliance control identifier
```

## The CreateRuleRequest object

```yaml
components:
  schemas:
    CreateRuleRequest:
      description: Request body for creating a detection rule
      type: object
      required:
      - name
      - asset_types
      - severity
      - query
      properties:
        name:
          type: string
          description: Unique rule name
          pattern: "\\S"
          maxLength: 255
        description:
          type: string
          description: Detailed rule description
          maxLength: 2000
        class:
          type: string
          description: Rule class - Must be 'config' (CSPM)
          pattern: "\\S"
        type:
          type: string
          description: Rule type - Must be 'DETECTION' (can be inferred if not provided)
        asset_types:
          type: array
          items:
            type: string
            pattern: "\\S"
          description: Array with single asset type identifier (exactly one required)
          minItems: 1
          maxItems: 1
        severity:
          type: string
          description: Rule severity (low, medium, high, critical, informational)
          pattern: "\\S"
        query:
          description: Query object containing XQL
          allOf:
          - "$ref": "#/components/schemas/QueryRequest"
        metadata:
          description: Metadata containing issue information
          allOf:
          - "$ref": "#/components/schemas/MetadataRequest"
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadataRequest"
          description: List of compliance metadata with control IDs
          maxItems: 100
        labels:
          type: array
          items:
            type: string
            maxLength: 100
          description: Custom labels (max 50, each max 100 chars)
          maxItems: 50
        enabled:
          type: boolean
          description: 'Rule enabled status (default: true)'
    QueryRequest:
      type: object
      description: Query object
      required:
      - xql
      properties:
        xql:
          type: string
          description: Valid XQL query string
          pattern: "\\S"
    MetadataRequest:
      type: object
      description: Metadata object
      properties:
        issue:
          description: Issue information
          allOf:
          - "$ref": "#/components/schemas/IssueRequest"
    IssueRequest:
      type: object
      description: Issue information
      properties:
        recommendation:
          type: string
          description: Remediation steps
          maxLength: 5000
    ComplianceMetadataRequest:
      type: object
      description: Compliance metadata object
      required:
      - control_id
      properties:
        control_id:
          type: string
          description: Compliance control identifier
          pattern: "\\S"
```

## The DetectionRuleBffWrapper object

```yaml
components:
  schemas:
    DetectionRuleBffWrapper:
      type: object
      properties:
        DATA:
          type: array
          items:
            "$ref": "#/components/schemas/DetectionRuleDomain"
          description: List of detection rules
          readOnly: true
        FILTER_COUNT:
          type: integer
          format: int64
          description: Count of detection rules matching the filter criteria
          readOnly: true
        TOTAL_COUNT:
          type: integer
          format: int64
          description: Total number of rules present in the service
          readOnly: true
    DetectionRuleDomain:
      type: object
      description: Detection rule domain object containing all rule properties
      properties:
        id:
          description: Unique detection rule identifier
          readOnly: true
          allOf:
          - "$ref": "#/components/schemas/UUID"
        sourceId:
          type: string
          description: This is the unique identifier if provided and module needs to maintain it but an optional parameter, preferred format is module_name_<UUID> If source_id is not provided it will be kept empty
          readOnly: true
        name:
          type: string
          description: Conditional. Unique rule name, only required when creating a new detection rule
        findingTypeId:
          type: integer
          format: int32
          description: Unique finding type id platform attribute related to xdm finding type
          readOnly: true
        module:
          description: Conditional. Only required when creating a new detection rule
          allOf:
          - "$ref": "#/components/schemas/SupportedModule"
        description:
          type: string
          description: Conditional. Only required when creating a new detection rule
        type:
          description: Conditional. Only required when creating a new detection rule
          allOf:
          - "$ref": "#/components/schemas/RuleType"
        subTypes:
          type: array
          items:
            "$ref": "#/components/schemas/SubType"
          description: Conditional. Only required when creating a new detection rule
        query:
          type: object
          additionalProperties: {}
          description: Conditional.This is the rule definition query described as an json object. The module can choose the parameters according to the use case. Only required when creating a new detection rule
        assetTypes:
          type: array
          items:
            type: string
          description: This is platform asset type id associated with detection rule
          readOnly: true
        assetType:
          type: string
          description: This is platform asset type id associated with detection rule
          readOnly: true
          deprecated: true
        severity:
          description: Conditional. It represents rules criticality and only required when creating a new detection rule
          allOf:
          - "$ref": "#/components/schemas/Severity"
        enhancedRemediation:
          type: boolean
          description: Indicates if enhanced remediation is available for a specific detection rule
          readOnly: true
        remediation:
          type: object
          additionalProperties: {}
          description: Actionable remediation steps to resolve the issue. Modules can decide the schema of the json object based on use case
        recommendation:
          type: string
          description: Steps/description for resolving the issue, usually it is detailed blob of text writeup
          deprecated: true
        criticalPaths:
          type: object
          additionalProperties: {}
          description: Critical Paths
        cloudType:
          description: Cloud Type associated with a detection rule
          allOf:
          - "$ref": "#/components/schemas/CloudType"
        validateQuery:
          type: boolean
          description: 'Indicates if a detection rule should only be validated for structure and semantics. Note: If true, rule will not be persisted.'
          default: false
        ruleExists:
          type: boolean
          description: 'Indicates if a detection rule with same name already exists. Note: If true, rule will not be persisted.'
          default: false
        systemDefault:
          type: boolean
          description: This specifies if the rule is out of box rule
          default: false
        enabled:
          type: boolean
          description: This field specified if rule is active or disabled
          default: true
        excluded:
          type: boolean
          description: This field specified if rule is excluded from default policy
          default: false
        additionalFields:
          type: object
          additionalProperties: {}
          description: Extra module specific metadata for the rule if required. Module can decide the format of json object but number of keys must be less than 50.
        labels:
          type:
          - array
          - 'null'
          items:
            type: string
            maxLength: 100
          description: Conditional. Only required when creating a new detection rule
          maxItems: 50
        startTs:
          type: integer
          format: int64
          description: Attribute indicating if detection rule should be be enabled at a certain timestamp
          readOnly: true
        endTs:
          type: integer
          format: int64
          description: Attribute indicating if detection rule should be be disabled after a certain timestamp
        lastModifiedBy:
          type: string
          description: This is unique identifier of the user who created/last updated the detection rule
          readOnly: true
          minLength: 1
        lastModifiedOn:
          type: integer
          format: int64
          description: Attribute indicating when the detection rule last created/modified
          readOnly: true
        createdBy:
          type: string
          description: User name or identifier who initially created the detection rule
        createdOn:
          type: integer
          format: int64
          description: Attribute indicating when the detection rule is created
          readOnly: true
        complianceStandards:
          type:
          - array
          - 'null'
          items:
            type: string
          description: The Compliance Standards for the rule
        controlIds:
          type:
          - array
          - 'null'
          items:
            type: string
          description: The Compliance Control Ids for the rule
        findingCategories:
          type: array
          items:
            type: string
          description: Finding Categories
        findingTypes:
          type: array
          items:
            type: string
          description: Finding Types
        cloneable:
          type: boolean
          description: Indicates if this rule can be cloned in query builder
          readOnly: true
      required:
      - name
      - module
      - description
      - type
      - query
      - severity
      - cloudType
      - lastModifiedBy
    UUID:
      type: string
      format: uuid
      pattern: "[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}"
    SupportedModule:
      type: string
      enum:
      - PLATFORM
      - CWP
      - CNAPP
      - CIEM
      - DSPM
      - API_SECURITY
      - CAS
      - CSPM
      - ASM
      - ITDR
      - CNS
      - ORPHAN
      - AISPM
    RuleType:
      type: string
      enum:
      - config
      - attack_path
      - network_reachability
      - identity
      - data
      - AI
    SubType:
      type: string
      enum:
      - build
      - run
      - permissions
    Severity:
      type: string
      enum:
      - informational
      - low
      - medium
      - high
      - critical
    CloudType:
      type: string
      enum:
      - all
      - aws
      - azure
      - gcp
      - alibaba_cloud
      - oci
      - other
      - ibm
```

