# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
Part: 3 of 7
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

## The WebControlInHierarchy object

```yaml
components:
  schemas:
    WebControlInHierarchy:
      type: object
      description: Lightweight control representation for Web API hierarchy requests/responses.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
          description: Control UUID (present in responses, absent in create requests)
        name:
          type: string
          minLength: 1
          maxLength: 256
        index:
          type: string
          default: ''
        description:
          type: string
          maxLength: 2048
          default: ''
        severity:
          type: string
          nullable: true
          enum:
          - critical
          - high
          - medium
          - low
          - informational
        category_id:
          type: string
          format: uuid
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control
```

## The WebSubcategoryInHierarchy object

```yaml
components:
  schemas:
    WebSubcategoryInHierarchy:
      type: object
      description: Subcategory with nested controls for Web API hierarchy.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          minLength: 1
          maxLength: 256
        description:
          type: string
          maxLength: 2048
          nullable: true
        parent_category_id:
          type: string
          format: uuid
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlInHierarchy"
    WebControlInHierarchy:
      type: object
      description: Lightweight control representation for Web API hierarchy requests/responses.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
          description: Control UUID (present in responses, absent in create requests)
        name:
          type: string
          minLength: 1
          maxLength: 256
        index:
          type: string
          default: ''
        description:
          type: string
          maxLength: 2048
          default: ''
        severity:
          type: string
          nullable: true
          enum:
          - critical
          - high
          - medium
          - low
          - informational
        category_id:
          type: string
          format: uuid
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control
```

## The WebCategoryInHierarchy object

```yaml
components:
  schemas:
    WebCategoryInHierarchy:
      type: object
      description: Category with nested controls and subcategories for Web API hierarchy.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          minLength: 1
          maxLength: 256
        description:
          type: string
          maxLength: 2048
          nullable: true
        parent_category_id:
          type: string
          format: uuid
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlInHierarchy"
        subcategories:
          type: array
          items:
            "$ref": "#/components/schemas/WebSubcategoryInHierarchy"
    WebControlInHierarchy:
      type: object
      description: Lightweight control representation for Web API hierarchy requests/responses.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
          description: Control UUID (present in responses, absent in create requests)
        name:
          type: string
          minLength: 1
          maxLength: 256
        index:
          type: string
          default: ''
        description:
          type: string
          maxLength: 2048
          default: ''
        severity:
          type: string
          nullable: true
          enum:
          - critical
          - high
          - medium
          - low
          - informational
        category_id:
          type: string
          format: uuid
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control
    WebSubcategoryInHierarchy:
      type: object
      description: Subcategory with nested controls for Web API hierarchy.
      required:
      - name
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          minLength: 1
          maxLength: 256
        description:
          type: string
          maxLength: 2048
          nullable: true
        parent_category_id:
          type: string
          format: uuid
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlInHierarchy"
```

## The WebControlMetadataResponse object

```yaml
components:
  schemas:
    WebControlMetadataResponse:
      type: object
      description: |
        Lightweight control representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - rule_ids
      properties:
        id:
          type: string
          format: uuid
          description: Control unique identifier
        name:
          type: string
          description: Control name
        rule_ids:
          type: array
          items:
            type: string
          description: List of rule IDs associated with this control
```

## The WebSubcategoryMetadataResponse object

```yaml
components:
  schemas:
    WebSubcategoryMetadataResponse:
      type: object
      description: |
        Lightweight subcategory representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - parent_category_id
      - controls
      properties:
        id:
          type: string
          format: uuid
          description: Subcategory unique identifier
        name:
          type: string
          description: Subcategory name
        parent_category_id:
          type: string
          format: uuid
          description: UUID of the parent category
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlMetadataResponse"
          description: Controls within this subcategory
    WebControlMetadataResponse:
      type: object
      description: |
        Lightweight control representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - rule_ids
      properties:
        id:
          type: string
          format: uuid
          description: Control unique identifier
        name:
          type: string
          description: Control name
        rule_ids:
          type: array
          items:
            type: string
          description: List of rule IDs associated with this control
```

## The WebCategoryMetadataResponse object

```yaml
components:
  schemas:
    WebCategoryMetadataResponse:
      type: object
      description: |
        Lightweight category representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - parent_category_id
      - controls
      - subcategories
      properties:
        id:
          type: string
          format: uuid
          description: Category unique identifier
        name:
          type: string
          description: Category name
        parent_category_id:
          type: string
          format: uuid
          nullable: true
          description: Always null for top-level categories
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlMetadataResponse"
          description: Controls directly under this category
        subcategories:
          type: array
          items:
            "$ref": "#/components/schemas/WebSubcategoryMetadataResponse"
          description: Subcategories within this category
    WebControlMetadataResponse:
      type: object
      description: |
        Lightweight control representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - rule_ids
      properties:
        id:
          type: string
          format: uuid
          description: Control unique identifier
        name:
          type: string
          description: Control name
        rule_ids:
          type: array
          items:
            type: string
          description: List of rule IDs associated with this control
    WebSubcategoryMetadataResponse:
      type: object
      description: |
        Lightweight subcategory representation with only essential fields.
        Used in the compliance metadata endpoint for lightweight hierarchy retrieval.
      required:
      - id
      - name
      - parent_category_id
      - controls
      properties:
        id:
          type: string
          format: uuid
          description: Subcategory unique identifier
        name:
          type: string
          description: Subcategory name
        parent_category_id:
          type: string
          format: uuid
          description: UUID of the parent category
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/WebControlMetadataResponse"
          description: Controls within this subcategory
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

