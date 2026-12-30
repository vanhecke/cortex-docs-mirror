# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
Part: 7 of 7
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
