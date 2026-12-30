# Controls

Path: Cortex Cloud APIs > Compliance Controls > Controls
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/controls
Part: 3 of 3
## Edit existing control (v1)

> Edit an existing compliance custom compliance control.\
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
  "/public_api/v1/compliance/edit_control":
    post:
      summary: Edit existing control (v1)
      description: |-
        Edit an existing compliance custom compliance control.

        **Custom categories:** The `category` and `subcategory` fields accept free-text values. If a value matches an existing category or subcategory, the control is associated with it. Otherwise, the API automatically creates a new category or subcategory. Since these fields accept free-text values, typos can unintentionally create new categories or subcategories instead of triggering an error. The API normalizes category and subcategory values to Title Case before storing them. For example, `my custom category` becomes `My Custom Category`.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: editControl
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
          description: Control updated successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the custom compliance control was edited successfully
        '400':
          "$ref": "#/components/responses/BadRequest"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Delete control (v1)

> Delete a compliance control specified by its ID.\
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
  "/public_api/v1/compliance/delete_control":
    post:
      summary: Delete control (v1)
      description: |-
        Delete a compliance control specified by its ID.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: deleteControl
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
          description: Control deleted successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the compliance control was successfully deleted
        '400':
          "$ref": "#/components/responses/BadRequest"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Get control by revision (v1)

> Get details of the compliance control specified by its revision ID, including inactive controls.\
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
paths:
  "/public_api/v1/compliance/get_control_by_revision":
    post:
      summary: Get control by revision (v1)
      description: |-
        Get details of the compliance control specified by its revision ID, including inactive controls.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getControlByRevision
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
                  - control_revision
                  properties:
                    control_revision:
                      type: string
                      description: Control revision ID
      responses:
        '200':
          description: Successfully retrieved control
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      control:
                        "$ref": "#/components/schemas/Control"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
