# Models

Path: Cortex Cloud APIs > Detection Rules Management > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/detection-rules-management/models
Part: 4 of 5
## The PublicRulesResponse object

```yaml
components:
  schemas:
    PublicRulesResponse:
      description: Response containing a list of detection rules with metadata
      type: object
      required:
      - data
      - metadata
      properties:
        data:
          type: array
          items:
            "$ref": "#/components/schemas/RuleData"
          description: List of detection rules matching the filter criteria
        metadata:
          description: Metadata about the response including counts
          allOf:
          - "$ref": "#/components/schemas/Metadata"
    RuleData:
      type: object
      description: Detection rule data
      properties:
        asset_types:
          type: array
          items:
            type: string
          description: Array of asset type identifiers
        class:
          type: string
          description: Rule class
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadata"
          description: Array of compliance metadata objects with full standard and control information
        compliance_standards:
          type: array
          items:
            type: string
          description: List of compliance standards associated with the rule
        created_by:
          type: string
          description: User who created the rule
        created_on:
          type: integer
          format: int64
          description: Timestamp when the rule was created (milliseconds since epoch)
        description:
          type: string
          description: Detailed description of the rule
        enabled:
          type: boolean
          description: Whether the rule is enabled
        id:
          type: string
          description: Unique identifier of the rule
        labels:
          type: array
          items:
            type: string
          description: Custom labels associated with the rule
        last_modified_by:
          type: string
          description: User who last modified the rule
        last_modified_on:
          type: integer
          format: int64
          description: Timestamp when the rule was last modified (milliseconds since epoch)
        module:
          type: string
          description: Module the rule belongs to
        name:
          type: string
          description: Name of the rule
        provider:
          type: string
          description: Cloud provider
        severity:
          type: string
          description: Severity level of the rule
          enum:
          - low
          - medium
          - high
          - critical
          - informational
        system_default:
          type: boolean
          description: Whether this is a system default rule
        type:
          type: string
          description: Type of the rule
          enum:
          - config
          - network
          - audit_event
          - anomaly
          - data
      required:
      - class
      - created_by
      - created_on
      - description
      - enabled
      - id
      - last_modified_by
      - last_modified_on
      - module
      - name
      - provider
      - severity
      - system_default
      - type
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
    Metadata:
      type: object
      description: Metadata containing count information
      required:
      - filter_count
      - total_count
      properties:
        filter_count:
          type: integer
          format: int64
          description: Number of rules matching the filter criteria
        total_count:
          type: integer
          format: int64
          description: Total number of rules available
```

## The QueryRequest object

```yaml
components:
  schemas:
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
```

## The QueryRequest1 object

```yaml
components:
  schemas:
    QueryRequest1:
      type: object
      description: Query object
      properties:
        xql:
          type: string
          description: XQL query string (only editable for custom config rules with XQL)
```

## The QueryResponse object

```yaml
components:
  schemas:
    QueryResponse:
      type: object
      description: Query object
      properties:
        xql:
          type: string
          description: XQL query string
```

## The RuleData object

```yaml
components:
  schemas:
    RuleData:
      type: object
      description: Detection rule data
      properties:
        asset_types:
          type: array
          items:
            type: string
          description: Array of asset type identifiers
        class:
          type: string
          description: Rule class
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadata"
          description: Array of compliance metadata objects with full standard and control information
        compliance_standards:
          type: array
          items:
            type: string
          description: List of compliance standards associated with the rule
        created_by:
          type: string
          description: User who created the rule
        created_on:
          type: integer
          format: int64
          description: Timestamp when the rule was created (milliseconds since epoch)
        description:
          type: string
          description: Detailed description of the rule
        enabled:
          type: boolean
          description: Whether the rule is enabled
        id:
          type: string
          description: Unique identifier of the rule
        labels:
          type: array
          items:
            type: string
          description: Custom labels associated with the rule
        last_modified_by:
          type: string
          description: User who last modified the rule
        last_modified_on:
          type: integer
          format: int64
          description: Timestamp when the rule was last modified (milliseconds since epoch)
        module:
          type: string
          description: Module the rule belongs to
        name:
          type: string
          description: Name of the rule
        provider:
          type: string
          description: Cloud provider
        severity:
          type: string
          description: Severity level of the rule
          enum:
          - low
          - medium
          - high
          - critical
          - informational
        system_default:
          type: boolean
          description: Whether this is a system default rule
        type:
          type: string
          description: Type of the rule
          enum:
          - config
          - network
          - audit_event
          - anomaly
          - data
      required:
      - class
      - created_by
      - created_on
      - description
      - enabled
      - id
      - last_modified_by
      - last_modified_on
      - module
      - name
      - provider
      - severity
      - system_default
      - type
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

## The RuleHistogramRequest object

```yaml
components:
  schemas:
    RuleHistogramRequest:
      type: object
      properties:
        table_name:
          type: string
        columns:
          type: array
          items:
            type: string
        enums:
          type: object
          additionalProperties:
            type: array
            items:
              "$ref": "#/components/schemas/EnumElement"
        filter_data:
          "$ref": "#/components/schemas/HistogramFilterData"
        max_values_per_column:
          type: integer
          format: int32
    EnumElement:
      type: object
      properties:
        NAME:
          type: string
        PRETTY_NAME:
          type: string
    HistogramFilterData:
      type: object
      properties:
        filter:
          type: object
          additionalProperties:
            type: array
            items:
              type: object
        userContext:
          "$ref": "#/components/schemas/UserContext"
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

## The RuleMigrationErrorLogRequest object

```yaml
components:
  schemas:
    RuleMigrationErrorLogRequest:
      type: object
      properties:
        item_type:
          type: string
```

## The RuleMigrationRequest object

```yaml
components:
  schemas:
    RuleMigrationRequest:
      type: object
      properties:
        item_type:
          "$ref": "#/components/schemas/UserSelectedOperation"
        migration_ts:
          type: integer
          format: int64
        user_selected_operations:
          type: array
          uniqueItems: true
          items:
            "$ref": "#/components/schemas/UserSelectedOperation"
          minItems: 1
      required:
      - user_selected_operations
    UserSelectedOperation:
      type: string
      enum:
      - cloudsec-rules
      - cloudsec-compliance-standards
      - cloudsec-policies
      - cloudsec-notifications
```

## The RuleMigrationStatusRequest object

```yaml
components:
  schemas:
    RuleMigrationStatusRequest:
      type: object
      properties:
        item_type:
          type: string
        activation_time:
          type: integer
          format: int64
```

## The RuleResponse object

```yaml
components:
  schemas:
    RuleResponse:
      description: Response for rule operations
      type: object
      properties:
        id:
          type: string
          description: Unique rule identifier
        name:
          type: string
          description: Rule name
        description:
          type: string
          description: Rule description
        rule_class:
          type: string
          description: Rule class
        type:
          type: string
          description: Rule type
        providers:
          type: array
          items:
            type: string
          description: Cloud providers (derived from asset_types)
        asset_types:
          type: array
          items:
            type: string
          description: Array of asset type identifiers
        severity:
          type: string
          description: Rule severity
        query:
          description: Query object
          allOf:
          - "$ref": "#/components/schemas/QueryResponse"
        metadata:
          description: Metadata containing issue information
          allOf:
          - "$ref": "#/components/schemas/MetadataResponse"
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadata1"
          description: Array of compliance metadata objects with full standard and control information
        labels:
          type: array
          items:
            type: string
          description: Custom labels
        enabled:
          type: boolean
          description: Rule enabled status
        system_default:
          type: boolean
          description: System default rule indicator
        created_by:
          type: string
          description: Creator identifier
        created_on:
          type: integer
          format: int64
          description: Creation timestamp (epoch milliseconds)
        last_modified_by:
          type: string
          description: Last modifier
        last_modified_on:
          type: integer
          format: int64
          description: Last modification timestamp (epoch milliseconds)
        deleted:
          type: boolean
          description: Deletion status
        deleted_at:
          type: integer
          format: int64
          description: Deletion timestamp (epoch milliseconds)
        deleted_by:
          type: string
          description: User who deleted the rule
    QueryResponse:
      type: object
      description: Query object
      properties:
        xql:
          type: string
          description: XQL query string
    MetadataResponse:
      type: object
      description: Metadata object
      properties:
        issue:
          description: Issue information
          allOf:
          - "$ref": "#/components/schemas/IssueResponse"
    IssueResponse:
      type: object
      description: Issue information
      properties:
        recommendation:
          type: string
          description: Remediation steps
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

## The RuleType object

```yaml
components:
  schemas:
    RuleType:
      type: string
      enum:
      - config
      - attack_path
      - network_reachability
      - identity
      - data
      - AI
```

## The RulesDataRequest object

```yaml
components:
  schemas:
    RulesDataRequest:
      type: object
      properties:
        extraData:
          type: string
        filter_data:
          "$ref": "#/components/schemas/FilterData"
        jsons:
          type: array
          items:
            type: string
    FilterData:
      type: object
      properties:
        filter:
          type: object
          additionalProperties:
            type: array
            items:
              type: object
        locked:
          type: object
          additionalProperties:
            type: array
            items:
              type: object
        paging:
          type: object
          additionalProperties:
            type: integer
            format: int32
        sort:
          type: array
          items:
            type: object
            additionalProperties:
              type: string
        userContext:
          "$ref": "#/components/schemas/UserContext"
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

## The RulesPublicDataRequest object

```yaml
components:
  schemas:
    RulesPublicDataRequest:
      description: Request body for querying detection rules
      type: object
      properties:
        filter:
          description: Filter criteria for searching rules
          allOf:
          - "$ref": "#/components/schemas/FilterCriteria"
        search_from:
          type: integer
          format: int32
          description: Offset index for pagination
        search_to:
          type: integer
          format: int32
          description: Ending index for pagination. The default is 100, and it can be up to 1000. For example, when `search_from` is `10` and `search_to` is `100`, the API retrieves results from index `10` through `100`.
          maximum: 1000
          default: 100
        sort:
          type: array
          items:
            "$ref": "#/components/schemas/SortCriteria"
          description: Sort criteria
    FilterCriteria:
      type: object
      description: Filter criteria supporting AND/OR logical operations and direct field searches
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterCriteria"
          description: Array of filter criteria to be combined with AND logic
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterCriteria"
          description: Array of filter criteria to be combined with OR logic
        SEARCH_FIELD:
          type: string
          description: Field name to search on
        SEARCH_TYPE:
          type: string
          description: Search operation type (EQ, NEQ, CONTAINS, NCONTAINS)
        SEARCH_VALUE:
          type: string
          description: Value to search for
    SortCriteria:
      type: object
      required:
      - FIELD
      properties:
        FIELD:
          type: string
          description: Field name to sort by
          pattern: "\\S"
        ORDER:
          type: string
          description: Sort order (ASC or DESC)
```

## The Severity object

```yaml
components:
  schemas:
    Severity:
      type: string
      enum:
      - informational
      - low
      - medium
      - high
      - critical
```

## The Sort object

```yaml
components:
  schemas:
    Sort:
      type: object
      properties:
        FIELD:
          type: string
        ORDER:
          type: string
```

## The SortCriteria object

```yaml
components:
  schemas:
    SortCriteria:
      type: object
      required:
      - FIELD
      properties:
        FIELD:
          type: string
          description: Field name to sort by
          pattern: "\\S"
        ORDER:
          type: string
          description: Sort order (ASC or DESC)
```

## The SubType object

```yaml
components:
  schemas:
    SubType:
      type: string
      enum:
      - build
      - run
      - permissions
```

## The SupportedModule object

```yaml
components:
  schemas:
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
```

