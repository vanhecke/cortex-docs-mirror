# Models

Path: Cortex Cloud APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/models
Part: 5 of 5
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
          description: Description of the compliance control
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

## The Rule object

```yaml
components:
  schemas:
    Rule:
      type: object
      required:
      - name
      - type
      - logical_id
      - scannable_assets
      - generate_findings
      - generate_issues
      - generate_scan_logs
      properties:
        name:
          type: string
          description: Rule name
        description:
          type: string
          description: Description of the rule
        type:
          type: string
          description: Rule type. `k8s` is deprecated; use `Kubernetes`. `CI_CD` is deprecated; use `CI/CD`.
          enum:
          - Identity
          - k8s
          - Kubernetes
          - VM
          - Config
          - Data
          - CI_CD
          - CI/CD
          - AI
          - ASM
          - Graph
          - Saas
        logical_id:
          type: string
          description: Logical identifier for the rule
        severity:
          type: string
          description: Rule severity level
          enum:
          - low
          - medium
          - high
          - critical
          default: low
        scannable_assets:
          type: array
          description: List of scannable asset types
          items:
            type: string
        remediation_steps:
          type: string
          description: Steps to remediate violations
        generate_findings:
          type: boolean
          description: Whether to generate findings for this rule
        generate_issues:
          type: boolean
          description: Whether to generate issues for this rule
        generate_scan_logs:
          type: boolean
          description: Whether to generate scan logs for this rule
```

## The Error object

```yaml
components:
  schemas:
    Error:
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
              description: Error message
            err_extra:
              type: object
              description: Additional error details
```

## The Findings object

```yaml
components:
  schemas:
    Findings:
      title: Findings
      type: object
      properties:
        ids:
          type: array
          items:
            type: string
```

## The Issues object

```yaml
components:
  schemas:
    Issues:
      type: array
      items:
        type: object
        properties:
          name:
            type: string
            description: Severity name
          pretty_name:
            type: string
          value:
            type: integer
            description: The number of issues with this level of severity
          ids:
            type: array
            description: List of issue IDs with this level of severity
            items:
              type: string
```

## The SuccessResponse object

```yaml
components:
  schemas:
    SuccessResponse:
      type: object
      properties:
        success:
          type: boolean
          description: Operation success status
```

## The Standard object

```yaml
components:
  schemas:
    Standard:
      type: object
      properties:
        id:
          type: string
          description: Standard ID
        name:
          type: string
          description: Standard name
        description:
          type: string
          description: Description of the standard
        publisher:
          type: string
          description: Standard publisher/organization
        labels:
          type: array
          description: List of labels for categorization
          items:
            type: string
        insertion_time:
          type: integer
          format: int64
          description: Creation timestamp (epoch)
        created_by:
          type: string
          description: User who created the standard
        is_custom:
          type: boolean
          description: Whether this is a custom standard
        controls_count:
          type: integer
          description: Number of associated controls
        controls_ids:
          type: array
          description: List of associated control IDs
          items:
            type: string
```

## The StandardFilter object

```yaml
components:
  schemas:
    StandardFilter:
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
          - id
          - publisher
          - is_custom
          - insertion_time
          - created_by
          - labels
          description: |-
            Identifies the compliance standard field the filter should match. Filters are based on the following keywords:
            - `name`: Compliance standard name
            - `id`: Compliance standard ID
            - `publisher`: Compliance standard publisher
            - `created_by`: User who created the compliance standard
            - `insertion_time`: When the compliance standard was created
            - `is_custom`: Whether the compliance standard is custom
            - `labels`: Compliance standard labels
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
          description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\n\n`eq` / `neq` / `contains` / `not_contains`: \n- `name`, `id`, `publisher`, `created_by`: String\n\n`gte` / `lte` / `range` / `relative_timestamp`: \n- `insertion_time``: Integer in timestamp epoch milliseconds\n\n`in`:\n- `is_custom`: Enum with possible values of `yes` or `no`\n\n`contains` / `not_contains`:\n- `labels`: Array of strings"
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `name`, `id`, `publisher`, `created_by`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `insertion_time`'
          - enum:
            - 'yes'
            - 'no'
            description: 'When the `field` value is one of the following, the `value` is type enum: `is_custom`'
          - type: array
            description: 'When the `field` value is one of the following, the `value` is an array of strings: `labels`'
            items:
              type: string
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter.
```
