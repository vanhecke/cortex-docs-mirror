# Controls

Path: Cortex Cloud APIs > Compliance Controls > Controls
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/controls
Part: 2 of 3
## Get compliance controls (v1)

> Compliance controls are measures related to the standard that ensure compliance and mitigate risks. Controls are built from one or more rules, the specific checks that run on an asset. Controls can be grouped into categories, for example RBAC and Pod security.\
> \
> Retrieve compliance control details with optional filtering, sorting and pagination.\
> - The response is concatenated using AND condition (OR is not supported)\
> - The maximum result set size is >100\
> - Offset is the zero-based number of assessment profiles from the start of the result set\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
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
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/get_controls":
    post:
      summary: Get compliance controls (v1)
      description: |-
        Compliance controls are measures related to the standard that ensure compliance and mitigate risks. Controls are built from one or more rules, the specific checks that run on an asset. Controls can be grouped into categories, for example RBAC and Pod security.

        Retrieve compliance control details with optional filtering, sorting and pagination.
        - The response is concatenated using AND condition (OR is not supported)
        - The maximum result set size is >100
        - Offset is the zero-based number of assessment profiles from the start of the result set

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getControls
      tags:
      - Controls
      requestBody:
        required: false
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      items:
                        "$ref": "#/components/schemas/Filter"
                    sort:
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
                          - modification_time
                          - id
                          default: creation_time
                          description: Sort according to this field
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          default: asc
                          description: Sort in ascending (`asc`) or descending (`desc`) order
                    search_from:
                      type: integer
                      minimum: 0
                      default: 0
                      description: |-
                        Integer representing the starting offset within the query result set from which you want compliance controls returned.
                        Compliance controls are returned as a zero-based list. Any compliance control indexed less than this value is not returned in the final result set and defaults to zero.
                    search_to:
                      type: integer
                      minimum: 1
                      default: 100
                      description: |-
                        Integer representing the end offset within the result set after which you do not want compliance controls returned.
                        Compliance controls in the compliance control list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all compliance controls to the end of the list.
      responses:
        '200':
          description: Successfully retrieved controls
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      total_count:
                        type: integer
                        description: Total number of controls
                      result_count:
                        type: integer
                        description: Number of controls matching filters + paging
                      controls:
                        type: array
                        items:
                          "$ref": "#/components/schemas/Control"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Get compliance control by ID (v1)

> Get details of the compliance control specified by its ID.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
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
paths:
  "/public_api/v1/compliance/get_control":
    post:
      summary: Get compliance control by ID (v1)
      description: |-
        Get details of the compliance control specified by its ID.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getControl
      tags:
      - Controls
      requestBody:
        required: true
        content:
          application/json:
            schema:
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
                      description: Compliance control ID
      responses:
        '200':
          description: Successfully retrieved control
          content:
            application/json:
              schema:
                type: object
                properties:
                  control:
                    type: object
                    properties:
                      CATEGORY:
                        type: string
                      CATEGORY_DESCRIPTION:
                        type: string
                      SUBCATEGORY:
                        type: string
                      SUBCATEGORY_DESCRIPTION:
                        type: string
                      CONTROL_ID:
                        type: string
                      STANDARDS:
                        type: array
                        items:
                          type: string
                      CONTROL_NAME:
                        type: string
                      SEVERITY:
                        type: string
                      SUPPORTED:
                        type: boolean
                      INSERTION_TIME:
                        type: integer
                      MODIFICATION_TIME:
                        type: integer
                      MODIFIED_BY:
                        type: 'null'
                      CREATED_BY:
                        type: string
                      DESCRIPTION:
                        type: string
                      MITIGATION:
                        type: 'null'
                      ADDITIONAL_DATA:
                        type: array
                        items:
                          type: object
                          properties: {}
                      COMPLIANCE_RULES:
                        type: array
                        items:
                          type: object
                          properties: {}
                      RULES:
                        type: integer
                      REVISION:
                        type: string
                      IMPACT:
                        type: 'null'
                      AUTOMATION_STATUS:
                        type: string
                      AUDIT_PROCEDURE:
                        type: 'null'
                      ENABLED:
                        type: boolean
                      IS_CUSTOM:
                        type: boolean
                      STATUS:
                        type: string
        '400':
          "$ref": "#/components/responses/BadRequest"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Add new control (v1)

> Create a custom compliance control.\
> \
> **Custom categories:** The `category` and `subcategory` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, `my custom category` becomes `My Custom Category`.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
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
paths:
  "/public_api/v1/compliance/add_control":
    post:
      summary: Add new control (v1)
      description: |-
        Create a custom compliance control.

        **Custom categories:** The `category` and `subcategory` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, `my custom category` becomes `My Custom Category`.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: addControl
      tags:
      - Controls
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  required:
                  - control_name
                  - category
                  properties:
                    control_name:
                      type: string
                      description: Name of the compliance control
                    description:
                      type: string
                      description: Description of the compliance control
                    category:
                      type: string
                      description: Category of the control. Free-text values are allowed. If the category exists, the control is attached to it; otherwise the new category is created. The category value is normalized to Title Case before storage.
                      maxLength: 300
                    subcategory:
                      type: string
                      description: Subcategory of the control. Free-text values are allowed. If the subcategory exists, the control is attached to it; otherwise the new subcategory is created. The subcategory value is normalized to Title Case before storage.
                      maxLength: 300
                    category_description:
                      type: string
                      description: Description of the category.
                      maxLength: 3000
                    subcategory_description:
                      type: string
                      description: Description of the subcategory.
                      maxLength: 3000
      responses:
        '200':
          description: Control added successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the compliance control creation was successful
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

