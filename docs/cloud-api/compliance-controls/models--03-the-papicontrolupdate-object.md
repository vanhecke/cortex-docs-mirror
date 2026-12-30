# Models

Path: Cortex Cloud APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/models
Part: 3 of 5
## The PapiControlUpdate object

```yaml
components:
  schemas:
    PapiControlUpdate:
      type: object
      description: |
        PAPI request body for updating a single control.
        Matches `PapiUpdateControlRequest` Pydantic model.
        All fields are optional; only included fields are updated.
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Updated control name
        description:
          type: string
          maxLength: 2048
          description: Updated description
        category_id:
          type: string
          format: uuid
          nullable: true
          description: Updated category or subcategory ID
        mitigation:
          type: string
          nullable: true
          description: Updated mitigation guidance
        impact:
          type: string
          nullable: true
          description: Updated impact description
        automation_status:
          type: string
          nullable: true
          description: Updated automation status
        audit_procedure:
          type: string
          nullable: true
          description: Updated audit procedure
        severity:
          type: string
          nullable: true
          description: Updated severity level
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control (replaces existing associations)
```

## The PapiBulkDeleteControls object

```yaml
components:
  schemas:
    PapiBulkDeleteControls:
      type: object
      description: PAPI request body for bulk deleting controls.
      required:
      - control_ids
      properties:
        control_ids:
          type: array
          items:
            type: string
          description: Array of control IDs to delete
```

## The BulkControlResultItem object

```yaml
components:
  schemas:
    BulkControlResultItem:
      type: object
      description: Result for a single item in a bulk control operation.
      required:
      - id
      - success
      properties:
        id:
          type: string
          description: Control ID
        success:
          type: boolean
          description: Whether the operation succeeded for this control
        error:
          type: string
          nullable: true
          description: Error message if the operation failed for this control
```

## The BulkControlResult object

```yaml
components:
  schemas:
    BulkControlResult:
      type: object
      description: |
        Aggregated result of a bulk control operation (create, update, or delete).
        Contains two arrays: `succeeded` lists controls that were processed successfully,
        and `failed` lists controls that encountered errors.
      required:
      - succeeded
      - failed
      properties:
        succeeded:
          type: array
          items:
            "$ref": "#/components/schemas/BulkControlResultItem"
          description: Controls that were successfully processed
        failed:
          type: array
          items:
            "$ref": "#/components/schemas/BulkControlResultItem"
          description: Controls that failed processing (each includes an `error` message)
    BulkControlResultItem:
      type: object
      description: Result for a single item in a bulk control operation.
      required:
      - id
      - success
      properties:
        id:
          type: string
          description: Control ID
        success:
          type: boolean
          description: Whether the operation succeeded for this control
        error:
          type: string
          nullable: true
          description: Error message if the operation failed for this control
```

## The BulkUpdateControlItem object

```yaml
components:
  schemas:
    BulkUpdateControlItem:
      type: object
      description: |
        Single item in a bulk update controls request. Must include `control_id` to identify
        the control to update. All other fields are optional; only included fields are updated.
      required:
      - control_id
      properties:
        control_id:
          type: string
          description: UUID of the control to update
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Updated control name
        description:
          type: string
          maxLength: 2048
          description: Updated description
        category_id:
          type: string
          format: uuid
          nullable: true
          description: Updated category or subcategory ID
        mitigation:
          type: string
          nullable: true
          description: Updated mitigation guidance
        impact:
          type: string
          nullable: true
          description: Updated impact description
        automation_status:
          type: string
          nullable: true
          description: Updated automation status
        audit_procedure:
          type: string
          nullable: true
          description: Updated audit procedure
        severity:
          type: string
          nullable: true
          description: Updated severity level
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control (replaces existing associations)
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message describing what went wrong
            err_extra:
              type: object
              description: Additional error details
          required:
          - err_code
          - err_msg
```

## The ImportJobResponse object

```yaml
components:
  schemas:
    ImportJobResponse:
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
        created_at:
          type: string
          format: date-time
```

## The ImportStandardResult object

```yaml
components:
  schemas:
    ImportStandardResult:
      type: object
      required:
      - folder
      - standard_name
      - status
      properties:
        folder:
          type: string
        standard_name:
          type: string
        status:
          type: string
          enum:
          - success
          - failed
        standard_id:
          type: string
          format: uuid
        categories_created:
          type: integer
        controls_created:
          type: integer
        error:
          type: object
          properties:
            code:
              type: string
            message:
              type: string
```

## The ImportStatusResponse object

```yaml
components:
  schemas:
    ImportStatusResponse:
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
        results:
          type: array
          items:
            "$ref": "#/components/schemas/ImportStandardResult"
    ImportStandardResult:
      type: object
      required:
      - folder
      - standard_name
      - status
      properties:
        folder:
          type: string
        standard_name:
          type: string
        status:
          type: string
          enum:
          - success
          - failed
        standard_id:
          type: string
          format: uuid
        categories_created:
          type: integer
        controls_created:
          type: integer
        error:
          type: object
          properties:
            code:
              type: string
            message:
              type: string
```

## The ExportRequest object

```yaml
components:
  schemas:
    ExportRequest:
      type: object
      properties:
        standard_ids:
          type: array
          items:
            type: string
            format: uuid
```

## The ExportJobResponse object

```yaml
components:
  schemas:
    ExportJobResponse:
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
        created_at:
          type: string
          format: date-time
```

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

