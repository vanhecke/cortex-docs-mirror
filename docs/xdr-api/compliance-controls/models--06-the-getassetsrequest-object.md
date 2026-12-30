# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
Part: 6 of 7
## The GetAssetsRequest object

```yaml
components:
  schemas:
    GetAssetsRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - assessment_profile_revision
          - last_evaluation_time
          properties:
            assessment_profile_revision:
              type: string
              description: Assessment profile revision identifier
            last_evaluation_time:
              type: integer
              format: int64
              description: Last evaluation timestamp in epoch format
            filters:
              type: array
              description: Array of filter objects for filtering assets
              items:
                "$ref": "#/components/schemas/AssetFilterObject"
            sort:
              "$ref": "#/components/schemas/AssetSortObject"
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: Starting index for pagination
            search_to:
              type: integer
              minimum: 1
              default: 100
              description: Ending index for pagination
    AssetFilterObject:
      type: object
      description: Filter object for querying compliance assets
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - asset_name
          - asset_type
          - status
          - rule_name
          - control_name
          - severity
          - rule_type
          - SEVERITY
          - ASSET_NAME
          - ASSET_TYPE
          - STATUS
          - RULE_NAME
          - CONTROL_NAME
          - RULE_TYPE
          description: Field to filter on
        operator:
          type: string
          description: Filter operator to apply
        value:
          type: string
          description: Value to filter by
      allOf:
      - if:
          properties:
            field:
              enum:
              - asset_name
              - rule_name
              - control_name
              - rule_type
              - ASSET_NAME
              - RULE_NAME
              - CONTROL_NAME
              - RULE_TYPE
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
              - contains
              - not_contains
      - if:
          properties:
            field:
              enum:
              - asset_type
              - status
              - severity
              - ASSET_TYPE
              - STATUS
              - SEVERITY
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
      - if:
          properties:
            field:
              enum:
              - status
              - STATUS
        then:
          properties:
            value:
              enum:
              - Failed
              - Passed
              - Not Assessed
      - if:
          properties:
            field:
              enum:
              - severity
              - SEVERITY
        then:
          properties:
            value:
              enum:
              - low
              - medium
              - high
              - critical
              - info
              - informational
    AssetSortObject:
      type: object
      properties:
        field:
          type: string
          enum:
          - asset_name
          - asset_type
          - status
          - rule_name
          - control_name
          - severity
          - rule_type
          description: Field to sort by
          default: asset_name
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort direction
```

## The AssetsResponse object

```yaml
components:
  schemas:
    AssetsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of assets available
            result_count:
              type: integer
              description: Number of assets matching the applied filters + paging
            filter_count:
              type: integer
              description: Number of assets matching the applied filters
            assets:
              type: array
              description: Array of compliance assets
              items:
                "$ref": "#/components/schemas/ComplianceAsset"
    ComplianceAsset:
      type: object
      description: Compliance asset information
      properties:
        ASSET_ID:
          type: string
          description: Identifier for the asset
        ASSET_NAME:
          type: string
          description: Name of the asset
        ASSET_TYPE:
          type: string
          description: Type of the asset
        STATUS:
          type: string
          enum:
          - FAILED
          - PASSED
          - NOT_ASSESSED
          description: Compliance status of the asset
        RULE_NAME:
          type: string
          description: Name of the compliance rule
        CONTROL:
          type: string
          description: Associated compliance control
        RULE_REVISION_ID:
          type: string
          description: Identifier for the compliance rule
        CONTROL_REVISION_ID:
          type: integer
          format: int64
          description: Identifier for the associated compliance control
        SOURCE:
          type: string
          description: Asset source
        SEVERITY:
          type: string
          enum:
          - low
          - medium
          - high
          - critical
          description: Severity level of the compliance issue
        RULE_TYPE:
          type: string
          description: Type of the compliance rule
        PROVIDER:
          type: string
          description: Cloud provider
        REGION:
          type: string
          description: Geographic region
        REALM:
          type: string
          description: Realm identifier
        TAGS:
          type: object
          additionalProperties:
            type: string
          description: Asset tags
        ORGANIZATION:
          type: string
          nullable: true
          description: Organization identifier
        ASSET_STRONG_ID:
          type: string
          description: Strong identifier for the asset
```

## The ComplianceAsset object

```yaml
components:
  schemas:
    ComplianceAsset:
      type: object
      description: Compliance asset information
      properties:
        ASSET_ID:
          type: string
          description: Identifier for the asset
        ASSET_NAME:
          type: string
          description: Name of the asset
        ASSET_TYPE:
          type: string
          description: Type of the asset
        STATUS:
          type: string
          enum:
          - FAILED
          - PASSED
          - NOT_ASSESSED
          description: Compliance status of the asset
        RULE_NAME:
          type: string
          description: Name of the compliance rule
        CONTROL:
          type: string
          description: Associated compliance control
        RULE_REVISION_ID:
          type: string
          description: Identifier for the compliance rule
        CONTROL_REVISION_ID:
          type: integer
          format: int64
          description: Identifier for the associated compliance control
        SOURCE:
          type: string
          description: Asset source
        SEVERITY:
          type: string
          enum:
          - low
          - medium
          - high
          - critical
          description: Severity level of the compliance issue
        RULE_TYPE:
          type: string
          description: Type of the compliance rule
        PROVIDER:
          type: string
          description: Cloud provider
        REGION:
          type: string
          description: Geographic region
        REALM:
          type: string
          description: Realm identifier
        TAGS:
          type: object
          additionalProperties:
            type: string
          description: Asset tags
        ORGANIZATION:
          type: string
          nullable: true
          description: Organization identifier
        ASSET_STRONG_ID:
          type: string
          description: Strong identifier for the asset
```

## The AssessmentResultFilterObject object

```yaml
components:
  schemas:
    AssessmentResultFilterObject:
      type: object
      description: Filter object for querying assessment results
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - labels
          description: Field to filter on (only 'labels' is supported)
        operator:
          type: string
          enum:
          - contains
          - not_contains
          description: |-
            Filter operator to apply. Valid values include:
            - `contains`
            - `not_contains`
        value:
          type: string
          description: Value to filter by
```

## The AssetFilterObject object

```yaml
components:
  schemas:
    AssetFilterObject:
      type: object
      description: Filter object for querying compliance assets
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - asset_name
          - asset_type
          - status
          - rule_name
          - control_name
          - severity
          - rule_type
          - SEVERITY
          - ASSET_NAME
          - ASSET_TYPE
          - STATUS
          - RULE_NAME
          - CONTROL_NAME
          - RULE_TYPE
          description: Field to filter on
        operator:
          type: string
          description: Filter operator to apply
        value:
          type: string
          description: Value to filter by
      allOf:
      - if:
          properties:
            field:
              enum:
              - asset_name
              - rule_name
              - control_name
              - rule_type
              - ASSET_NAME
              - RULE_NAME
              - CONTROL_NAME
              - RULE_TYPE
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
              - contains
              - not_contains
      - if:
          properties:
            field:
              enum:
              - asset_type
              - status
              - severity
              - ASSET_TYPE
              - STATUS
              - SEVERITY
        then:
          properties:
            operator:
              enum:
              - eq
              - neq
      - if:
          properties:
            field:
              enum:
              - status
              - STATUS
        then:
          properties:
            value:
              enum:
              - Failed
              - Passed
              - Not Assessed
      - if:
          properties:
            field:
              enum:
              - severity
              - SEVERITY
        then:
          properties:
            value:
              enum:
              - low
              - medium
              - high
              - critical
              - info
              - informational
```

## The Filter object

```yaml
components:
  schemas:
    Filter:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - name
          - category
          - subcategory
          - is_custom
          - creation_time
          - created_by
          - modified_by
          - modification_time
          - id
          - description
          description: |-
            Identifies the compliance control field the filter should match. Filters are based on the following keywords:
            - `name`: Compliance control name
            - `category` : Compliance control category
            - `subcategory`: Compliance control subcategory
            - `description`: Compliance control description
            - `created_by`: Creator of the compliance control
            - `modified_by`: Modifier of the compliance control
            - `id`: Compliance control ID
            - `creation_time`: Compliance control's creation time
            - `modification_time`: Compliance control's modification time
            - `is_custom`: Whether the compliance control is custom
        operator:
          enum:
          - eq
          - neq
          - contains
          - not_contains
          - gte
          - lte
          - range
          - relative_timestamp
          - in
          description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`: String\n\n`gte`, `lte`, `range`, `relative_timestamp`: \n- `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds\n\n`in`:\n- `is_custom`: valid values are `yes` or `no`"
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `name`, `category`, `subcategory`, `created_by`, `modified_by`, `id`, `description`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`'
          - enum:
            - 'yes'
            - 'no'
            description: 'When the `field` value is one of the following, the `value` is type enum: `is_custom`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
```

## The Control object

```yaml
components:
  schemas:
    Control:
      type: object
      properties:
        id:
          type: string
          description: Compliance control ID
        name:
          type: string
          description: Compliance control name
        description:
          type: string
          description: Description of the ompliance control
        category:
          type: string
          description: Compliance control category
        subcategory:
          type: string
          description: Compliance control subcategory
        creation_time:
          type: integer
          format: int64
          description: Creation timestamp
        modification_time:
          type: integer
          format: int64
          description: Last modification timestamp
        created_by:
          type: string
          description: User who created the control
        modified_by:
          type: string
          description: User who last modified the control
        is_custom:
          type: boolean
          description: Whether this is a custom control
```

## The ComplianceReport object

```yaml
components:
  schemas:
    ComplianceReport:
      type: object
      description: Archived compliance assessment report
      properties:
        REPORT_ID:
          type: integer
          description: Report ID. Use it as `report_id` in **Generate a download link for a compliance report**.
        STANDARD_NAME:
          type: string
          description: Compliance standard name
        ASSESSMENT_PROFILE:
          type: string
          description: Assessment profile name
        ASSET_GROUP:
          type: string
          description: Asset group name
        SCORE:
          type: number
          description: Compliance score
        CONTROLS_STATUS:
          type: array
          description: Number of controls per status
          items:
            type: object
            properties:
              count:
                type: integer
              value:
                type: string
              pretty_name:
                type: string
        FAILED_CONTROLS_SEVERITY:
          type: array
          description: Severity breakdown of failed controls
          items:
            type: object
            properties:
              count:
                type: integer
              value:
                type: string
              pretty_name:
                type: string
        EVALUATION_TIME:
          type: integer
          format: int64
          description: Evaluation time, epoch milliseconds (UTC)
        ASSESSMENT_PROFILE_ID:
          type: string
          description: Assessment profile ID
        CSV_FILE_DELETED:
          type: boolean
          description: "`true` when the CSV file is no longer available for download (by default, 3 days after the evaluation time)"
```

## The ReportFilter object

```yaml
components:
  schemas:
    ReportFilter:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          enum:
          - standard_name
          - assessment_profile_name
          - asset_group_name
          - score
          - evaluation_time
          description: |-
            Identifies the compliance report field the filter should match. Filters are based on the following keywords:
            - `standard_name`: Standard name
            - `assessment_profile_name`: Assessment profile name
            - `asset_group_name`: Asset Group name
            - `score`: Compliance score
            - `evaluation_time`: Evaluation time
        operator:
          enum:
          - eq
          - neq
          - contains
          - not_contains
          - gte
          - lte
          - range
          - relative_timestamp
          description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `standard_name`, `assessment_profile_name`, `asset_group_name`: String\n\n`gte` / `lte` / `range` / `relative_timestamp`: \n- `evaluation_time``: Integer in timestamp epoch milliseconds\n\n`gte` / `lte` / `eq` / `neq`:\n- `score`: Integer"
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `standard_name`, `assessment_profile_name`, `asset_group_name`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `evaluation_time`, `score`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
```

