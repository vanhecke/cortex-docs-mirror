# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
Part: 5 of 7
## The CatalogDataRow object

```yaml
components:
  schemas:
    CatalogDataRow:
      type: object
      description: A single row of catalog data for the assessment calc job.
      required:
      - standard_id
      - standard_name
      - standard_revision
      - control_id
      - control_name
      - control_index
      - control_revision
      properties:
        standard_id:
          type: string
          description: UUID of the standard.
        standard_name:
          type: string
          description: Name of the standard.
        standard_revision:
          type: integer
          format: int64
          description: Revision of the standard.
        standard_labels:
          type: array
          items:
            type: string
          default: []
        control_id:
          type: string
          description: UUID of the control.
        control_name:
          type: string
          description: Name of the control.
        control_index:
          type: string
          description: Index of the control.
        control_revision:
          type: integer
          format: int64
          description: Revision of the control.
        control_severity:
          type: string
          nullable: true
        control_category:
          type: string
          nullable: true
        control_sub_category:
          type: string
          nullable: true
        control_is_custom:
          type: boolean
          default: false
```

## The GetAssessmentProfilesRequest object

```yaml
components:
  schemas:
    GetAssessmentProfilesRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          properties:
            filters:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentProfileFilter"
            sort:
              "$ref": "#/components/schemas/AssessmentProfileSortObject"
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: 'Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50.'
            search_to:
              type: integer
              minimum: 1
              default: 100
              description: 'Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles.'
    AssessmentProfileFilter:
      type: object
      properties:
        field:
          type: string
          description: |-
            Identifies the assessment profile field the filter should match. Filters are based on the following keywords:
            - `name`: Assessment profile name
            - `standard_name` : Standard name
            - `description`: Assessment profile description
            - `asset_group_name`: Asset Group name
            - `created_by`: Creator of the assessment profile
            - `modified_by`: Modifier of the assessment profile
            - `id`: Assessment profile ID
            - `report_type`: Report type
            - `standard_id`: Standard ID
            - `creation_time`: Assessment profile's creation time
            - `modification_time`: Assessment profile's modification time
            - `enabled`: Whether the assessment profile is enabled
            - `asset_group_id`: Asset Group ID
        operator:
          type: string
          description: |-
            Identifies the comparison operator you want to use for this filter. Valid keywords are:

            `eq` / `neq` / `contains` / `not_contains`

            - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String

            `gte`, `lte`, `range`, `relative_timestamp`
            - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds

            `in`
            - `enabled`: valid values are `yes` or `no`

            `eq` / `neq`
            - `asset_group_id`: String
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`'
          - enum:
            - 'yes'
            - 'no'
            description: 'When the `field` value is one of the following, the `value` is type enum: `enabled`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
    AssessmentProfileSortObject:
      type: object
      properties:
        field:
          type: string
          enum:
          - name
          - category
          - subcategory
          - creation_time
          - created_by
          - modified_by
          - modified_ts
          - id
          - description
          - standard_name
          - standard_id
          - enabled
          - asset_group_name
          - modification_time
          - report_type
          default: creation_time
          description: Sort according to this field
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort in ascending (`asc`) or descending (`desc`) order
```

## The EditAssessmentProfileRequest object

```yaml
components:
  schemas:
    EditAssessmentProfileRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - id
          properties:
            id:
              type: string
              description: Assessment profile ID
            enabled:
              oneOf:
              - type: string
                enum:
                - 'yes'
                - 'no'
                description: |-
                  Whether the assessment profile is enabled. Valid values are:
                  - `yes`
                  - `no`
              - type: boolean
                description: Whether the assessment profile is enabled
              description: Enable or disable the assessment profile
            profile_name:
              type: string
              description: Name of the assessment profile
            description:
              type: string
              description: Description of the assessment profile
            report_targets:
              type: array
              description: List of email addresses for reports
              items:
                type: string
                format: email
            report_type:
              type: string
              enum:
              - ALL
              - PDF
              - CSV
              - NONE
              description: |-
                Type of reporting. Valid values include:
                - `ALL`
                - `PDF`
                - `CSV`
                - `NONE`
            evaluation_frequency:
              type: string
              description: Cron expression for assessment report evaluation frequency
              format: cron
            asset_group_id:
              type: integer
              description: Asset group ID
            standard_id:
              type: string
              description: Compliance standard ID
```

## The AssessmentProfileFilter object

```yaml
components:
  schemas:
    AssessmentProfileFilter:
      type: object
      properties:
        field:
          type: string
          description: |-
            Identifies the assessment profile field the filter should match. Filters are based on the following keywords:
            - `name`: Assessment profile name
            - `standard_name` : Standard name
            - `description`: Assessment profile description
            - `asset_group_name`: Asset Group name
            - `created_by`: Creator of the assessment profile
            - `modified_by`: Modifier of the assessment profile
            - `id`: Assessment profile ID
            - `report_type`: Report type
            - `standard_id`: Standard ID
            - `creation_time`: Assessment profile's creation time
            - `modification_time`: Assessment profile's modification time
            - `enabled`: Whether the assessment profile is enabled
            - `asset_group_id`: Asset Group ID
        operator:
          type: string
          description: |-
            Identifies the comparison operator you want to use for this filter. Valid keywords are:

            `eq` / `neq` / `contains` / `not_contains`

            - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String

            `gte`, `lte`, `range`, `relative_timestamp`
            - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds

            `in`
            - `enabled`: valid values are `yes` or `no`

            `eq` / `neq`
            - `asset_group_id`: String
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`'
          - enum:
            - 'yes'
            - 'no'
            description: 'When the `field` value is one of the following, the `value` is type enum: `enabled`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
```

## The AssessmentProfileSortObject object

```yaml
components:
  schemas:
    AssessmentProfileSortObject:
      type: object
      properties:
        field:
          type: string
          enum:
          - name
          - category
          - subcategory
          - creation_time
          - created_by
          - modified_by
          - modified_ts
          - id
          - description
          - standard_name
          - standard_id
          - enabled
          - asset_group_name
          - modification_time
          - report_type
          default: creation_time
          description: Sort according to this field
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort in ascending (`asc`) or descending (`desc`) order
```

## The AssetSortObject object

```yaml
components:
  schemas:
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

## The AssessmentProfile object

```yaml
components:
  schemas:
    AssessmentProfile:
      type: object
      properties:
        id:
          type: string
          description: Assessment profile ID
        name:
          type: string
          description: Assessment profile name
        description:
          type: string
          description: Description of the assessment profile
        enabled:
          type: boolean
          description: Whether the assessment profile is enabled
        standard_id:
          type: string
          description: Standard ID
        standard_name:
          type: string
          description: Standard name
        asset_group_id:
          type: integer
          description: Asset Group ID
        asset_group_name:
          type: string
          description: Asset Group name
        report_type:
          type: string
          description: Report type
        report_targets:
          type: array
          items:
            type: string
            format: email
        evaluation_frequency:
          type: string
        creation_time:
          type: string
          format: date-time
          description: Assessment profile creation time
        modification_time:
          type: string
          format: date-time
          description: Assessment profile modification time
        created_by:
          type: string
          description: Assessment profile creator
        modified_by:
          type: string
          description: Assesment profile modified by
```

## The AssessmentProfilesResponse object

```yaml
components:
  schemas:
    AssessmentProfilesResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of records
            result_count:
              type: integer
              description: Number of records matching the filter + paging
            assessment_profiles:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentProfile"
    AssessmentProfile:
      type: object
      properties:
        id:
          type: string
          description: Assessment profile ID
        name:
          type: string
          description: Assessment profile name
        description:
          type: string
          description: Description of the assessment profile
        enabled:
          type: boolean
          description: Whether the assessment profile is enabled
        standard_id:
          type: string
          description: Standard ID
        standard_name:
          type: string
          description: Standard name
        asset_group_id:
          type: integer
          description: Asset Group ID
        asset_group_name:
          type: string
          description: Asset Group name
        report_type:
          type: string
          description: Report type
        report_targets:
          type: array
          items:
            type: string
            format: email
        evaluation_frequency:
          type: string
        creation_time:
          type: string
          format: date-time
          description: Assessment profile creation time
        modification_time:
          type: string
          format: date-time
          description: Assessment profile modification time
        created_by:
          type: string
          description: Assessment profile creator
        modified_by:
          type: string
          description: Assesment profile modified by
```

## The AssessmentProfileResponse object

```yaml
components:
  schemas:
    AssessmentProfileResponse:
      "$ref": "#/components/schemas/AssessmentProfile"
    AssessmentProfile:
      type: object
      properties:
        id:
          type: string
          description: Assessment profile ID
        name:
          type: string
          description: Assessment profile name
        description:
          type: string
          description: Description of the assessment profile
        enabled:
          type: boolean
          description: Whether the assessment profile is enabled
        standard_id:
          type: string
          description: Standard ID
        standard_name:
          type: string
          description: Standard name
        asset_group_id:
          type: integer
          description: Asset Group ID
        asset_group_name:
          type: string
          description: Asset Group name
        report_type:
          type: string
          description: Report type
        report_targets:
          type: array
          items:
            type: string
            format: email
        evaluation_frequency:
          type: string
        creation_time:
          type: string
          format: date-time
          description: Assessment profile creation time
        modification_time:
          type: string
          format: date-time
          description: Assessment profile modification time
        created_by:
          type: string
          description: Assessment profile creator
        modified_by:
          type: string
          description: Assesment profile modified by
```

## The GetAssessmentResultsRequest object

```yaml
components:
  schemas:
    GetAssessmentResultsRequest:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentResultFilterObject"
              description: Array of filter objects
      required:
      - request_data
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

## The AssessmentResultsResponse object

```yaml
components:
  schemas:
    AssessmentResultsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of assessment results available
            result_count:
              type: integer
              description: Number of assessment results matching the applied filters
            standard_filter_count:
              type: integer
              description: Count from standard filter processing
            standard_total_count:
              type: integer
              description: Total count from standard processing
            data:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentResult"
              description: Array of assessment profile results
    AssessmentResult:
      type: object
      description: Individual assessment profile result data
```

## The AssessmentResult object

```yaml
components:
  schemas:
    AssessmentResult:
      type: object
      description: Individual assessment profile result data
```

