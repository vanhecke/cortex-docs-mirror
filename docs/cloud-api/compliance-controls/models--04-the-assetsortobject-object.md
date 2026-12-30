# Models

Path: Cortex Cloud APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/models
Part: 4 of 5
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
          description: Assessment profile modified by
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
          description: Assessment profile modified by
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
          description: Assessment profile modified by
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

