# Detection Rules

Path: Cortex Cloud APIs > Detection Rules Management > Detection Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/detection-rules-management/detection-rules
Part: 3 of 3
## Get Rule By Id

```yaml
paths:
  "/public_api/v1/rule/{id}":
    get:
      operationId: getDetectionRuleById
      description: Retrieves a specific detection rule by its unique identifier. Returns the complete rule configuration including query, compliance metadata, and labels.
      parameters:
      - description: api_key_id authentication identifier
        in: header
        name: x-xdr-auth-id
        required: true
        schema:
          type: string
      - description: Unique identifier of the detection rule to retrieve
        in: path
        name: id
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Rule successfully retrieved
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RuleResponse"
        '400':
          description: Bad Request - Invalid ID format
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found - Rule does not exist
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '429':
          description: Too Many Requests
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '502':
          description: Bad Gateway
        '503':
          description: Service Unavailable
      summary: Get Rule By Id
      tags:
      - Detection Rules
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
    ValidationErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        metadata:
          "$ref": "#/components/schemas/Metadata1"
    Metadata1:
      type: object
      properties:
        err_extra:
          type: array
          items:
            "$ref": "#/components/schemas/ErrorDetail"
    ErrorDetail:
      type: object
      properties:
        field:
          type: string
        message:
          type: string
```

## Delete Detection Rule

```yaml
paths:
  "/public_api/v1/rule/{id}":
    delete:
      operationId: deleteDetectionRule
      description: Permanently deletes a detection rule by its unique identifier. This action cannot be undone. Only custom rules can be deleted; system default rules cannot be removed.
      parameters:
      - description: api_key_id authentication identifier
        in: header
        name: x-xdr-auth-id
        required: true
        schema:
          type: string
      - description: Unique identifier of the detection rule to delete
        in: path
        name: id
        required: true
        schema:
          type: string
      responses:
        '204':
          description: Rule successfully deleted (no content)
        '400':
          description: Bad Request - Invalid ID format
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found - Rule does not exist
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '429':
          description: Too Many Requests
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '502':
          description: Bad Gateway
        '503':
          description: Service Unavailable
      summary: Delete Detection Rule
      tags:
      - Detection Rules
components:
  schemas:
    ValidationErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        metadata:
          "$ref": "#/components/schemas/Metadata1"
    Metadata1:
      type: object
      properties:
        err_extra:
          type: array
          items:
            "$ref": "#/components/schemas/ErrorDetail"
    ErrorDetail:
      type: object
      properties:
        field:
          type: string
        message:
          type: string
```

## Update Detection Rule

```yaml
paths:
  "/public_api/v1/rule/{id}":
    patch:
      operationId: updateDetectionRule
      description: Updates an existing detection rule with the provided fields. Only the fields included in the request body will be updated. The rule_class field is required for validation.
      parameters:
      - description: api_key_id authentication identifier
        in: header
        name: x-xdr-auth-id
        required: true
        schema:
          type: string
      - description: Unique identifier of the detection rule to update
        in: path
        name: id
        required: true
        schema:
          type: string
      requestBody:
        description: Request body for updating a detection rule
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UpdateRuleRequest"
        required: true
      responses:
        '200':
          description: Rule successfully updated
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RuleResponse"
        '400':
          description: Bad Request - Invalid parameters
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found - Rule does not exist
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '409':
          description: Conflict - Name already exists
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '429':
          description: Too Many Requests
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidationErrorResponse"
        '502':
          description: Bad Gateway
        '503':
          description: Service Unavailable
      summary: Update Detection Rule
      tags:
      - Detection Rules
components:
  schemas:
    UpdateRuleRequest:
      description: Request body for updating a detection rule
      type: object
      required:
      - rule_class
      properties:
        name:
          type: string
          description: Rule name (must be unique if changed)
          maxLength: 255
        description:
          type: string
          description: Rule description
          maxLength: 2000
        rule_class:
          type: string
          description: Rule class - Must be 'config' (CSPM)
        type:
          type: string
          description: Rule type - Must be 'DETECTION'
        asset_types:
          type: array
          items:
            type: string
          description: Array with single asset type identifier (exactly one if provided)
          minItems: 1
          maxItems: 1
        severity:
          type: string
          description: Rule severity (low, medium, high, critical, informational)
        query:
          description: Query object containing XQL (only editable for custom config rules with XQL)
          allOf:
          - "$ref": "#/components/schemas/QueryRequest1"
        metadata:
          description: Metadata containing issue information
          allOf:
          - "$ref": "#/components/schemas/MetadataRequest1"
        compliance_metadata:
          type: array
          items:
            "$ref": "#/components/schemas/ComplianceMetadataRequest1"
          description: List of compliance metadata with control IDs
          maxItems: 100
        labels:
          type: array
          items:
            type: string
            maxLength: 100
          description: Custom labels (max 50, each max 100 chars)
          maxItems: 50
        enabled:
          type: boolean
          description: Rule enabled status
    QueryRequest1:
      type: object
      description: Query object
      properties:
        xql:
          type: string
          description: XQL query string (only editable for custom config rules with XQL)
    MetadataRequest1:
      type: object
      description: Metadata object
      properties:
        issue:
          description: Issue information
          allOf:
          - "$ref": "#/components/schemas/IssueRequest1"
    IssueRequest1:
      type: object
      description: Issue information
      properties:
        recommendation:
          type: string
          description: Remediation steps
          maxLength: 5000
    ComplianceMetadataRequest1:
      type: object
      description: Compliance metadata object
      properties:
        control_id:
          type: string
          description: Compliance control identifier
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
    ValidationErrorResponse:
      type: object
      properties:
        err_msg:
          type: string
        metadata:
          "$ref": "#/components/schemas/Metadata1"
    Metadata1:
      type: object
      properties:
        err_extra:
          type: array
          items:
            "$ref": "#/components/schemas/ErrorDetail"
    ErrorDetail:
      type: object
      properties:
        field:
          type: string
        message:
          type: string
```
