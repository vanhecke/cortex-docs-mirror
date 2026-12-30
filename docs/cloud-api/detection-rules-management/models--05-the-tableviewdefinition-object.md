# Models

Path: Cortex Cloud APIs > Detection Rules Management > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/detection-rules-management/models
Part: 5 of 5
## The TableViewDefinition object

```yaml
components:
  schemas:
    TableViewDefinition:
      type: object
      properties:
        PREDEFINED_FILTER:
          "$ref": "#/components/schemas/PredefinedFilter"
        TABLE_NAME:
          type: string
        TABLE_DESCRIPTION:
          type: string
        COLUMN_DEFINITIONS:
          type: array
          items:
            "$ref": "#/components/schemas/ColumnDefinition"
        EXPORT_METHODS:
          type: array
          items:
            type: object
            additionalProperties: {}
        DATA_ID:
          type: string
        DATASET_ID:
          type: string
        DATA_TYPE:
          type: string
        KEY_COLUMN:
          type: string
        ENTITY_TYPE:
          type: string
        DEFAULT_COLUMN_USED:
          type: boolean
        TIME_FIELD:
          type: string
        TABLE_CONFIGURATION:
          type: object
          additionalProperties: {}
        AGGREGATED_COLUMN_DATA:
          type: object
          additionalProperties: {}
        TOTAL_WIDGETS:
          type: integer
          format: int32
        VIEW_DATA:
          type: object
          additionalProperties: {}
    PredefinedFilter:
      type: object
      properties:
        filter:
          type: object
          additionalProperties: {}
        sort:
          type: array
          items:
            "$ref": "#/components/schemas/Sort"
    Sort:
      type: object
      properties:
        FIELD:
          type: string
        ORDER:
          type: string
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

## The UUID object

```yaml
components:
  schemas:
    UUID:
      type: string
      format: uuid
      pattern: "[a-fA-F0-9]{8}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{4}-[a-fA-F0-9]{12}"
```

## The UnifiedQueryDefinition object

```yaml
components:
  schemas:
    UnifiedQueryDefinition:
      type: object
      properties:
        xql:
          type: string
        json:
          type: object
          additionalProperties: {}
```

## The UnifiedRuleSeverity object

```yaml
components:
  schemas:
    UnifiedRuleSeverity:
      type: string
      enum:
      - INFORMATIONAL
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
```

## The UnifiedRuleType object

```yaml
components:
  schemas:
    UnifiedRuleType:
      type: string
      enum:
      - SILENT
      - DETECTION
      - FINDING
```

## The UpdateRuleRequest object

```yaml
components:
  schemas:
    UpdateRuleRequest:
      description: Request body for updating a detection rule
      type: object
      required:
      - rule_class
      properties:
        name:
          type: string
          description: Rule name (must be unique if changed)
          maxLength: 255
        description:
          type: string
          description: Rule description
          maxLength: 2000
        rule_class:
          type: string
          description: Rule class - Must be 'config' (CSPM)
        type:
          type: string
          description: Rule type - Must be 'DETECTION'
        asset_types:
          type: array
          items:
            type: string
          description: Array with single asset type identifier (exactly one if provided)
          minItems: 1
          maxItems: 1
        severity:
          type: string
          description: Rule severity (low, medium, high, critical, informational)
        query:
          description: Query object containing XQL (only editable for custom config rules with XQL)
          allOf:
          - "$ref": "#/components/schemas/QueryRequest1"
        metadata:
          description: Metadata containing issue information
          allOf:
          - "$ref": "#/components/schemas/MetadataRequest1"
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadataRequest1"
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
          description: Rule enabled status
    QueryRequest1:
      type: object
      description: Query object
      properties:
        xql:
          type: string
          description: XQL query string (only editable for custom config rules with XQL)
    MetadataRequest1:
      type: object
      description: Metadata object
      properties:
        issue:
          description: Issue information
          allOf:
          - "$ref": "#/components/schemas/IssueRequest1"
    IssueRequest1:
      type: object
      description: Issue information
      properties:
        recommendation:
          type: string
          description: Remediation steps
          maxLength: 5000
    ComplianceMetadataRequest1:
      type: object
      description: Compliance metadata object
      properties:
        control_id:
          type: string
          description: Compliance control identifier
```

## The UserContext object

```yaml
components:
  schemas:
    UserContext:
      type: object
      properties:
        isAdmin:
          type: boolean
        sbacEnabled:
          type: boolean
        assetScope:
          "$ref": "#/components/schemas/AssetScope"
        incidentScope:
          "$ref": "#/components/schemas/IncidentScope"
        incidentDomains:
          type: array
          items:
            type: string
        assetGroupIds:
          type: array
          items:
            type: integer
            format: int32
    AssetScope:
      type: string
      enum:
      - NO_ASSETS
      - ALL_ASSETS
      - ASSET_GROUPS
    IncidentScope:
      type: string
      enum:
      - NO_INCIDENT
      - ALL_INCIDENT
      - INCIDENT_GROUPS
```

## The UserSelectedOperation object

```yaml
components:
  schemas:
    UserSelectedOperation:
      type: string
      enum:
      - cloudsec-rules
      - cloudsec-compliance-standards
      - cloudsec-policies
      - cloudsec-notifications
```

## The ValidationErrorResponse object

```yaml
components:
  schemas:
    ValidationErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        metadata:
          "$ref": "#/components/schemas/Metadata1"
    Metadata1:
      type: object
      properties:
        err_extra:
          type: array
          items:
            "$ref": "#/components/schemas/ErrorDetail"
    ErrorDetail:
      type: object
      properties:
        field:
          type: string
        message:
          type: string
```
