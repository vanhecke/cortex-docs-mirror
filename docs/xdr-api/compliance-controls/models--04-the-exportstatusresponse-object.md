# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
Part: 4 of 7
## The ExportStatusResponse object

```yaml
components:
  schemas:
    ExportStatusResponse:
      type: object
      required:
      - job_id
      - status
      - created_at
      properties:
        job_id:
          type: string
          format: uuid
        status:
          type: string
          enum:
          - pending
          - processing
          - completed
          - failed
        created_at:
          type: string
          format: date-time
        completed_at:
          type: string
          format: date-time
          nullable: true
        total_standards:
          type: integer
        processed_standards:
          type: integer
        download_url:
          type: string
          nullable: true
```

## The FilterParams object

```yaml
components:
  schemas:
    FilterParams:
      type: object
      properties:
        WILDCARD_FILTERABLE:
          type: boolean
          default: false
        HIGHLIGHT_TYPEAHEAD:
          type: boolean
          default: false
        EXPAND_TREE_ON_SEARCH:
          type: boolean
          default: false
        IS_COUNTABLE:
          type: boolean
          default: false
        ENUM_VALUES:
          type: array
          nullable: true
          items:
            type: object
            properties:
              NAME:
                type: string
              PRETTY_NAME:
                type: string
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
          description: Lowercase field name matching the key in get_data DATA rows
        FIELD_PRETTY_NAME:
          type: string
          description: Human-readable column header
        DATA_TYPE:
          type: string
          enum:
          - TEXT
          - TIMESTAMP
          - ENUM
          - ARRAY
          - JSON
        COLUMN_TYPE:
          type: string
          enum:
          - DEFAULT
          default: DEFAULT
        IS_HIDDEN:
          type: boolean
          default: false
        SORTABLE:
          type: boolean
          default: false
        FILTERABLE:
          type: boolean
          default: false
        FILTER_PARAMS:
          "$ref": "#/components/schemas/FilterParams"
        ORDER_POSITION:
          type: integer
          default: 0
    FilterParams:
      type: object
      properties:
        WILDCARD_FILTERABLE:
          type: boolean
          default: false
        HIGHLIGHT_TYPEAHEAD:
          type: boolean
          default: false
        EXPAND_TREE_ON_SEARCH:
          type: boolean
          default: false
        IS_COUNTABLE:
          type: boolean
          default: false
        ENUM_VALUES:
          type: array
          nullable: true
          items:
            type: object
            properties:
              NAME:
                type: string
              PRETTY_NAME:
                type: string
```

## The PredefinedFilter object

```yaml
components:
  schemas:
    PredefinedFilter:
      type: object
      properties:
        filter:
          nullable: true
        sort:
          type: array
          nullable: true
          items: {}
```

## The SortObject object

```yaml
components:
  schemas:
    SortObject:
      type: object
      required:
      - FIELD
      - ORDER
      properties:
        FIELD:
          type: string
          description: Field name to sort by (matches FIELD_NAME in ColumnDefinition)
        ORDER:
          type: string
          enum:
          - ASC
          - DESC
```

## The Paging object

```yaml
components:
  schemas:
    Paging:
      type: object
      required:
      - from
      - to
      properties:
        from:
          type: integer
          minimum: 0
          description: Zero-based start index
        to:
          type: integer
          minimum: 0
          description: Exclusive end index (to - from = page size)
```

## The FilterData object

```yaml
components:
  schemas:
    FilterData:
      type: object
      properties:
        sort:
          type: array
          items:
            "$ref": "#/components/schemas/SortObject"
          default: []
        filter:
          nullable: true
          description: Predicate filter object (AND/OR tree of Filter conditions)
        free_text:
          type: string
          default: ''
        visible_columns:
          type: array
          nullable: true
          items:
            type: string
        locked:
          type: object
          nullable: true
          description: |
            Locked (non-user-removable) filter predicates. Optional.

            For `COMPLIANCE_CONTROLS`, a legacy way to scope to a standard is an
            `AND` array with a `SEARCH_FIELD: "STANDARDS"` predicate
            (`SEARCH_TYPE: "ARRAY_CONTAINS"`) whose `SEARCH_VALUE` is the standard
            name. This is **not required** — the preferred approach is a
            `standard_name` predicate in `filter_data.filter`. If neither is
            supplied, all controls are returned.
        paging:
          "$ref": "#/components/schemas/Paging"
    SortObject:
      type: object
      required:
      - FIELD
      - ORDER
      properties:
        FIELD:
          type: string
          description: Field name to sort by (matches FIELD_NAME in ColumnDefinition)
        ORDER:
          type: string
          enum:
          - ASC
          - DESC
    Paging:
      type: object
      required:
      - from
      - to
      properties:
        from:
          type: integer
          minimum: 0
          description: Zero-based start index
        to:
          type: integer
          minimum: 0
          description: Exclusive end index (to - from = page size)
```

## The ViewDataReply object

```yaml
components:
  schemas:
    ViewDataReply:
      type: object
      required:
      - TOTAL_COUNT
      - FILTER_COUNT
      - DATA
      properties:
        TOTAL_COUNT:
          type: integer
          description: Total number of records in the table (unfiltered)
        FILTER_COUNT:
          type: integer
          description: Number of records matching the current filter/page
        DATA:
          type: array
          description: |
            List of row objects. Field names are lowercase and match the
            `FIELD_NAME` values returned by `GET /get_view_def`.
          items:
            type: object
            additionalProperties: true
```

## The S2SRuleItem object

```yaml
components:
  schemas:
    S2SRuleItem:
      type: object
      description: |
        A single rule to associate with a control.
        Accepts BOTH be3 rule-payload spellings (CRTX-265311):
          * canonical: `rule_id` / `rule_type` (single-control public-API path,
            migration/content-sync models, and the persisted contract).
          * controls-catalog rule-management / bulk path: `_logic_id` (aliased to
            `rule_id`) and `type` (aliased to `rule_type`). That path forwards raw
            rule objects that also carry display fields (`name`, `description`,
            `severity`, `_scannable_assets`, `_generate_*`); those extra fields are
            IGNORED, not rejected.

        The persisted contract is UNCHANGED — the compliance_control_rules PK is `(control_id, control_revision, rule_id, rule_type)`; only the accepted INPUT keys are widened.
      required:
      - rule_id
      additionalProperties: true
      properties:
        rule_id:
          type: string
          description: 'Identifier of the rule to associate. Accepts either `rule_id` or the be3 `_logic_id` alias.

            '
        _logic_id:
          type: string
          description: 'be3 rule-management alias for `rule_id`. Either `rule_id` or `_logic_id` must be present.

            '
        rule_type:
          type: string
          description: 'Type of the rule (e.g. ''custom'', ''ootb''). Accepts either `rule_type` or the be3 `type` alias. Defaults to ''custom''.

            '
          default: custom
        type:
          type: string
          description: be3 rule-management alias for `rule_type`.
```

## The RuleWithType object

```yaml
components:
  schemas:
    RuleWithType:
      type: object
      description: A single rule entry with its type, name, and severity.
      required:
      - rule_id
      - rule_name
      - rule_type
      - rule_severity
      properties:
        rule_id:
          type: string
          description: Identifier of the rule.
        rule_name:
          type: string
          description: Display name of the rule (empty until enriched from rule service).
        rule_type:
          type: string
          description: Type of the rule (e.g. 'config', 'custom', 'ootb').
        rule_severity:
          type: string
          description: Severity of the rule (empty until enriched from rule service).
```

## The S2SSearchCondition object

```yaml
components:
  schemas:
    S2SSearchCondition:
      type: object
      description: A single filter condition for the standards search endpoint.
      required:
      - field
      - value
      properties:
        field:
          type: string
          description: Field name to filter on (e.g. 'name', 'is_custom', 'labels').
        operator:
          type: string
          description: Comparison operator (e.g. 'eq', 'contains', 'in').
          default: eq
        value:
          description: Value to compare against.
```

## The S2SSearchSort object

```yaml
components:
  schemas:
    S2SSearchSort:
      type: object
      description: Sort specification for the standards search endpoint.
      required:
      - field
      properties:
        field:
          type: string
          description: Field name to sort by.
        order:
          type: string
          description: 'Sort direction: ''asc'' or ''desc''.'
          default: desc
          enum:
          - asc
          - desc
```

## The S2SSearchPaging object

```yaml
components:
  schemas:
    S2SSearchPaging:
      type: object
      description: Pagination specification for the standards search endpoint.
      properties:
        offset:
          type: integer
          description: Number of results to skip.
          default: 0
          minimum: 0
        limit:
          type: integer
          description: Maximum number of results to return.
          default: 50
          minimum: 1
          maximum: 200
```

## The S2SSearchFilterData object

```yaml
components:
  schemas:
    S2SSearchFilterData:
      type: object
      description: Filter data envelope for the standards search endpoint.
      properties:
        conditions:
          type: array
          items:
            "$ref": "#/components/schemas/S2SSearchCondition"
          default: []
        sort:
          type: array
          items:
            "$ref": "#/components/schemas/S2SSearchSort"
          default: []
        paging:
          "$ref": "#/components/schemas/S2SSearchPaging"
    S2SSearchCondition:
      type: object
      description: A single filter condition for the standards search endpoint.
      required:
      - field
      - value
      properties:
        field:
          type: string
          description: Field name to filter on (e.g. 'name', 'is_custom', 'labels').
        operator:
          type: string
          description: Comparison operator (e.g. 'eq', 'contains', 'in').
          default: eq
        value:
          description: Value to compare against.
    S2SSearchSort:
      type: object
      description: Sort specification for the standards search endpoint.
      required:
      - field
      properties:
        field:
          type: string
          description: Field name to sort by.
        order:
          type: string
          description: 'Sort direction: ''asc'' or ''desc''.'
          default: desc
          enum:
          - asc
          - desc
    S2SSearchPaging:
      type: object
      description: Pagination specification for the standards search endpoint.
      properties:
        offset:
          type: integer
          description: Number of results to skip.
          default: 0
          minimum: 0
        limit:
          type: integer
          description: Maximum number of results to return.
          default: 50
          minimum: 1
          maximum: 200
```

## The S2SStandardsMetadataFilterData object

```yaml
components:
  schemas:
    S2SStandardsMetadataFilterData:
      type: object
      description: |
        Filter data envelope for the S2S compliance metadata endpoint.

        Mirrors the be3 `filter_data` shape used by sibling search endpoints
        but scoped to the small set of metadata filters: `standard_ids`,
        `control_ids`, `rule_ids`, `is_custom`.

        Filter conditions are expressed via the `conditions` array of
        `S2SSearchCondition` (field/operator/value triplets). Multiple
        conditions are combined with AND semantics; multiple conditions on
        the same field are intersected.
      properties:
        conditions:
          type: array
          description: |
            List of filter conditions. Supported `field` values:
            - `standard_ids` / `control_ids` / `rule_ids` (operator `in`/`eq`, value: list of strings)
            - `is_custom` (operator `eq`, value: bool)
          items:
            "$ref": "#/components/schemas/S2SSearchCondition"
        sort:
          type: array
          description: Sort specifications (currently informational; result order is service-defined).
          items:
            "$ref": "#/components/schemas/S2SSearchSort"
        paging:
          "$ref": "#/components/schemas/S2SSearchPaging"
    S2SSearchCondition:
      type: object
      description: A single filter condition for the standards search endpoint.
      required:
      - field
      - value
      properties:
        field:
          type: string
          description: Field name to filter on (e.g. 'name', 'is_custom', 'labels').
        operator:
          type: string
          description: Comparison operator (e.g. 'eq', 'contains', 'in').
          default: eq
        value:
          description: Value to compare against.
    S2SSearchSort:
      type: object
      description: Sort specification for the standards search endpoint.
      required:
      - field
      properties:
        field:
          type: string
          description: Field name to sort by.
        order:
          type: string
          description: 'Sort direction: ''asc'' or ''desc''.'
          default: desc
          enum:
          - asc
          - desc
    S2SSearchPaging:
      type: object
      description: Pagination specification for the standards search endpoint.
      properties:
        offset:
          type: integer
          description: Number of results to skip.
          default: 0
          minimum: 0
        limit:
          type: integer
          description: Maximum number of results to return.
          default: 50
          minimum: 1
          maximum: 200
```

## The ContentSyncStandard object

```yaml
components:
  schemas:
    ContentSyncStandard:
      type: object
      description: A single standard in the content sync payload.
      required:
      - id
      - name
      - version
      - release_date
      - revision
      properties:
        id:
          type: string
          description: UUID of the standard.
        name:
          type: string
          description: Name of the standard.
        version:
          type: string
          description: Version string.
        description:
          type: string
          description: Description of the standard.
          default: ''
        publisher:
          type: string
          nullable: true
          description: Publisher of the standard.
        release_date:
          type: string
          description: Release date of the standard.
        labels:
          type: array
          items:
            type: string
          description: Labels for the standard.
          default: []
        status:
          type: string
          description: 'Status: ACTIVE or INACTIVE.'
          default: ACTIVE
        revision:
          type: integer
          format: int64
          description: Content-addressable revision hash.
        is_custom:
          type: boolean
          description: Whether this is a custom standard.
          default: false
        control_ids:
          type: array
          items:
            type: string
          description: List of control UUIDs belonging to this standard.
          default: []
```

## The ContentSyncControl object

```yaml
components:
  schemas:
    ContentSyncControl:
      type: object
      description: A single control in the content sync payload.
      required:
      - id
      - name
      - index
      - revision
      properties:
        id:
          type: string
          description: UUID of the control.
        name:
          type: string
          description: Name of the control.
        index:
          type: string
          description: Index of the control within its standard.
        description:
          type: string
          description: Description of the control.
          default: ''
        severity:
          type: string
          nullable: true
          description: Severity level.
        category:
          type: string
          nullable: true
          description: Category name string (mapped to category entity in Postgres).
        sub_category:
          type: string
          nullable: true
          description: Sub-category name string (mapped to child category entity).
        is_custom:
          type: boolean
          description: Whether this is a custom control.
          default: false
        status:
          type: string
          description: 'Status: ACTIVE or INACTIVE.'
          default: ACTIVE
        revision:
          type: integer
          format: int64
          description: Content-addressable revision hash.
        mitigation:
          type: string
          nullable: true
        impact:
          type: string
          nullable: true
        automation_status:
          type: string
          nullable: true
        audit_procedure:
          type: string
          nullable: true
```

## The ContentSyncStandardToControlRelation object

```yaml
components:
  schemas:
    ContentSyncStandardToControlRelation:
      type: object
      description: A standard-to-control relation.
      required:
      - standard_id
      - control_id
      - revision
      properties:
        standard_id:
          type: string
          description: UUID of the standard.
        control_id:
          type: string
          description: UUID of the control.
        revision:
          type: integer
          format: int64
          description: Revision hash for this relation.
```

## The ContentSyncControlToRuleRelation object

```yaml
components:
  schemas:
    ContentSyncControlToRuleRelation:
      type: object
      description: A control-to-rule relation.
      required:
      - control_id
      - rule_id
      properties:
        control_id:
          type: string
          description: UUID of the control.
        rule_id:
          type: string
          description: ID of the rule.
        asset_type_id:
          type: string
          nullable: true
          description: Asset type ID for the rule.
        logic_id:
          type: string
          nullable: true
          description: Logic ID for the rule.
```

