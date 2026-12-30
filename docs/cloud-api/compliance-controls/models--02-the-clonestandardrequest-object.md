# Models

Path: Cortex Cloud APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/models
Part: 2 of 5
## The CloneStandardRequest object

```yaml
components:
  schemas:
    CloneStandardRequest:
      type: object
      description: Request body for cloning a compliance standard.
      required:
      - name
      properties:
        name:
          type: string
          description: Name for the cloned standard (required).
        description:
          type: string
          nullable: true
          description: Description for the cloned standard. If empty or omitted, the cloned standard's description will be empty.
```

## The CloneStandardControlResponse object

```yaml
components:
  schemas:
    CloneStandardControlResponse:
      type: object
      description: Control representation in the clone standard response.
      properties:
        id:
          type: string
          description: New control UUID.
        name:
          type: string
        index:
          type: string
        description:
          type: string
        severity:
          type: string
          nullable: true
        category_id:
          type: string
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          description: Rule IDs associated with this control.
```

## The CloneStandardSubcategoryResponse object

```yaml
components:
  schemas:
    CloneStandardSubcategoryResponse:
      type: object
      description: Subcategory representation in the clone standard response.
      properties:
        id:
          type: string
          description: New subcategory UUID.
        name:
          type: string
        description:
          type: string
          nullable: true
        parent_category_id:
          type: string
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardControlResponse"
    CloneStandardControlResponse:
      type: object
      description: Control representation in the clone standard response.
      properties:
        id:
          type: string
          description: New control UUID.
        name:
          type: string
        index:
          type: string
        description:
          type: string
        severity:
          type: string
          nullable: true
        category_id:
          type: string
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          description: Rule IDs associated with this control.
```

## The CloneStandardCategoryResponse object

```yaml
components:
  schemas:
    CloneStandardCategoryResponse:
      type: object
      description: Category representation in the clone standard response.
      properties:
        id:
          type: string
          description: New category UUID.
        name:
          type: string
        description:
          type: string
          nullable: true
        parent_category_id:
          type: string
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardControlResponse"
        subcategories:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardSubcategoryResponse"
    CloneStandardControlResponse:
      type: object
      description: Control representation in the clone standard response.
      properties:
        id:
          type: string
          description: New control UUID.
        name:
          type: string
        index:
          type: string
        description:
          type: string
        severity:
          type: string
          nullable: true
        category_id:
          type: string
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          description: Rule IDs associated with this control.
    CloneStandardSubcategoryResponse:
      type: object
      description: Subcategory representation in the clone standard response.
      properties:
        id:
          type: string
          description: New subcategory UUID.
        name:
          type: string
        description:
          type: string
          nullable: true
        parent_category_id:
          type: string
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardControlResponse"
```

## The CloneStandardResponse object

```yaml
components:
  schemas:
    CloneStandardResponse:
      type: object
      description: |
        Response model for a cloned compliance standard with full hierarchy.
        Returns the newly created standard with all its deep-copied categories,
        subcategories, controls, and rule associations.
      required:
      - id
      - name
      - is_custom
      - created_by
      - insert_ts
      - revision
      properties:
        id:
          type: string
          description: New standard UUID.
        name:
          type: string
          description: Name of the cloned standard.
        version:
          type: string
          nullable: true
          description: Always null for cloned standards.
        description:
          type: string
          description: Description of the cloned standard.
        publisher:
          type: string
          nullable: true
        release_date:
          type: string
          nullable: true
          description: Always null for cloned standards.
        labels:
          type: array
          items:
            type: string
          description: Labels copied from the source standard.
        is_custom:
          type: boolean
          description: Always true for cloned standards.
        revision:
          type: integer
          format: int64
        created_by:
          type: string
        modified_by:
          type: string
          nullable: true
        insert_ts:
          type: integer
          format: int64
        modify_ts:
          type: integer
          format: int64
          nullable: true
        categories:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardCategoryResponse"
          description: Full hierarchy of deep-copied categories with subcategories and controls.
    CloneStandardCategoryResponse:
      type: object
      description: Category representation in the clone standard response.
      properties:
        id:
          type: string
          description: New category UUID.
        name:
          type: string
        description:
          type: string
          nullable: true
        parent_category_id:
          type: string
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardControlResponse"
        subcategories:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardSubcategoryResponse"
    CloneStandardControlResponse:
      type: object
      description: Control representation in the clone standard response.
      properties:
        id:
          type: string
          description: New control UUID.
        name:
          type: string
        index:
          type: string
        description:
          type: string
        severity:
          type: string
          nullable: true
        category_id:
          type: string
          nullable: true
        rule_ids:
          type: array
          items:
            type: string
          description: Rule IDs associated with this control.
    CloneStandardSubcategoryResponse:
      type: object
      description: Subcategory representation in the clone standard response.
      properties:
        id:
          type: string
          description: New subcategory UUID.
        name:
          type: string
        description:
          type: string
          nullable: true
        parent_category_id:
          type: string
          nullable: true
        controls:
          type: array
          items:
            "$ref": "#/components/schemas/CloneStandardControlResponse"
```

## The PapiStandardResponse object

```yaml
components:
  schemas:
    PapiStandardResponse:
      type: object
      description: |
        PAPI response model for a compliance standard.
        Fields match be3 PAPI v1 `Standard` schema (snake_case naming).
      required:
      - id
      - name
      - is_custom
      - created_by
      - insert_ts
      - revision
      properties:
        id:
          type: string
          description: Standard unique identifier
        name:
          type: string
          description: Standard name
        description:
          type: string
          description: Standard description
        version:
          type: string
          description: Standard version string
        publisher:
          type: string
          nullable: true
          description: Standard publisher/organization
        release_date:
          type: string
          description: Release date
        created_by:
          type: string
          description: User who created the standard
        insert_ts:
          type: integer
          format: int64
          description: Creation timestamp (epoch milliseconds)
        modify_ts:
          type: integer
          format: int64
          nullable: true
          description: Last modification timestamp (epoch milliseconds)
        is_custom:
          type: boolean
          description: Whether this is a custom standard
        labels:
          type: array
          items:
            type: string
          description: List of labels for categorization
        revision:
          type: integer
          format: int64
          description: Content-addressable revision hash (signed 64-bit integer)
```

## The PapiStandardCreate object

```yaml
components:
  schemas:
    PapiStandardCreate:
      type: object
      description: PAPI request body for creating a standard.
      required:
      - name
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Standard name (unique per tenant)
        version:
          type: string
          default: '1.0'
          description: Standard version string
        description:
          type: string
          maxLength: 2048
          default: ''
          description: Standard description
        publisher:
          type: string
          nullable: true
          description: Standard publisher/organization
        release_date:
          type: string
          default: ''
          description: Release date string
        labels:
          type: array
          items:
            type: string
            minLength: 1
            maxLength: 64
          maxItems: 20
          description: Optional labels (max 20 items, each max 64 chars)
```

## The PapiStandardUpdate object

```yaml
components:
  schemas:
    PapiStandardUpdate:
      type: object
      description: |
        PAPI request body for updating a standard. All fields are optional;
        only included fields are updated.
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Updated name (must remain unique per tenant)
        version:
          type: string
          description: Updated version string
        description:
          type: string
          maxLength: 2048
          description: Updated description
        publisher:
          type: string
          nullable: true
          description: Updated publisher/organization
        labels:
          type: array
          items:
            type: string
            minLength: 1
            maxLength: 64
          maxItems: 20
          description: Replaces the entire labels array
```

## The PapiCategoryResponse object

```yaml
components:
  schemas:
    PapiCategoryResponse:
      type: object
      description: PAPI response model for a compliance category.
      required:
      - id
      - standard_id
      - name
      - created_at
      - created_by
      properties:
        id:
          type: string
          format: uuid
          description: System-generated UUID v4
        standard_id:
          type: string
          format: uuid
          description: UUID of the parent standard
        parent_category_id:
          type: string
          format: uuid
          nullable: true
          description: UUID of the parent category (null for top-level categories)
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Category name
        description:
          type: string
          maxLength: 2048
          nullable: true
          description: Optional description
        created_at:
          type: integer
          description: Creation timestamp (epoch seconds)
        modified_at:
          type: integer
          nullable: true
          description: Last modification timestamp (epoch seconds)
        created_by:
          type: string
          description: User who created the resource
        modified_by:
          type: string
          nullable: true
          description: User who last modified the resource
```

## The PapiCategoryCreate object

```yaml
components:
  schemas:
    PapiCategoryCreate:
      type: object
      description: PAPI request body for creating a category.
      required:
      - standard_id
      - name
      properties:
        standard_id:
          type: string
          format: uuid
          description: UUID of the parent standard
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Category name
        description:
          type: string
          maxLength: 2048
          nullable: true
          description: Optional description
        parent_category_id:
          type: string
          format: uuid
          nullable: true
          description: |
            Set to a top-level category UUID to create a subcategory.
            Set to `null` or omit to create a top-level category.
```

## The PapiCategoryUpdate object

```yaml
components:
  schemas:
    PapiCategoryUpdate:
      type: object
      description: |
        PAPI request body for updating a category. Only `name` and `description`
        can be updated; `parent_category_id` is immutable.
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Updated category name
        description:
          type: string
          maxLength: 2048
          nullable: true
          description: Updated description
```

## The PapiControlResponse object

```yaml
components:
  schemas:
    PapiControlResponse:
      type: object
      description: |
        PAPI response model for a compliance control.
        Matches `PapiControlResponse` Pydantic model (snake_case v2 naming).
      required:
      - id
      - standard_id
      - name
      - index
      - description
      - is_custom
      - revision
      - created_by
      - insert_ts
      properties:
        id:
          type: string
          description: Control unique identifier
        standard_id:
          type: string
          description: UUID of the parent standard this control belongs to
        category_id:
          type: string
          nullable: true
          description: UUID of the category or subcategory this control belongs to (null if uncategorized)
        name:
          type: string
          description: Control name
        index:
          type: string
          description: Control index/number within the standard
        description:
          type: string
          description: Control description
        mitigation:
          type: string
          nullable: true
          description: Mitigation guidance
        impact:
          type: string
          nullable: true
          description: Impact description
        automation_status:
          type: string
          nullable: true
          description: Automation status
        audit_procedure:
          type: string
          nullable: true
          description: Audit procedure
        severity:
          type: string
          nullable: true
          description: Control severity level
        is_custom:
          type: boolean
          description: Whether this is a custom (user-created) control
        revision:
          type: integer
          format: int64
          description: Content-addressable revision hash (signed 64-bit integer)
        created_by:
          type: string
          description: User who created the control
        modified_by:
          type: string
          nullable: true
          description: User who last modified the control
        insert_ts:
          type: integer
          format: int64
          description: Creation timestamp (epoch milliseconds)
        modify_ts:
          type: integer
          format: int64
          nullable: true
          description: Last modification timestamp (epoch milliseconds)
        rule_ids:
          type: array
          items:
            type: string
          description: List of rule IDs associated with this control
```

## The PapiControlCreate object

```yaml
components:
  schemas:
    PapiControlCreate:
      type: object
      description: |
        PAPI request body for creating a single control.
        Matches `PapiCreateControlRequest` Pydantic model.
      required:
      - standard_id
      - name
      - category_id
      properties:
        standard_id:
          type: string
          format: uuid
          description: UUID of the parent standard
        name:
          type: string
          minLength: 1
          maxLength: 256
          description: Control name
        index:
          type: string
          default: ''
          description: Control index/number within the standard (e.g., "1.1", "4.2")
        description:
          type: string
          maxLength: 2048
          default: ''
          description: Control description
        category_id:
          type: string
          format: uuid
          description: UUID of the parent category or subcategory (required)
        mitigation:
          type: string
          nullable: true
          description: Mitigation guidance
        impact:
          type: string
          nullable: true
          description: Impact description
        automation_status:
          type: string
          nullable: true
          description: Automation status (e.g., "automated", "manual")
        audit_procedure:
          type: string
          nullable: true
          description: Audit procedure
        rule_ids:
          type: array
          items:
            type: string
          nullable: true
          description: Optional list of rule IDs to associate with this control
```

