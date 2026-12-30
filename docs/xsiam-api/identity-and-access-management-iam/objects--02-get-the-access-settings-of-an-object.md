# Objects

Path: Cortex XSIAM APIs > Identity and Access Management (IAM) > Objects
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/identity-and-access-management-iam/objects
Part: 2 of 3
## Get the access settings of an object

> Returns the general access setting of an object and the role of every principal that has access to it, including the owner. A principal is a user, a user group, or an API key principal.\
> \
> The calling API key must have permission to share the object.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/object/get_access":
    post:
      tags:
      - Objects
      summary: Get the access settings of an object
      description: |-
        Returns the general access setting of an object and the role of every principal that has access to it, including the owner. A principal is a user, a user group, or an API key principal.

        The calling API key must have permission to share the object.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: getObjectAccess
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        required: true
        description: Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/AclObjectGetAccessRequest"
      responses:
        '200':
          description: The access settings of the object.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectGetAccessResponse"
        '400':
          description: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '401':
          description: Unauthorized access. The calling API key or its ID is missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '403':
          description: Forbidden. The calling API key cannot share the object, or the object is a system object whose access is managed by the system.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '404':
          description: Not found. No object of the specified type exists with the specified ID.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '500':
          description: Internal server error. An unexpected error occurred.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
components:
  schemas:
    AclObjectGetAccessRequest:
      type: object
      description: Request body for getting the access settings of an object.
      additionalProperties: false
      required:
      - object_type
      - object_id
      properties:
        object_type:
          type: string
          description: |-
            Type of the object. The value is case-insensitive.

            - `dashboards`: Dashboards.
            - `report_templates`: Report templates.
            - `scripts`: Automation scripts.
            - `playbooks`: Playbooks.
            - `xql_library`: Saved queries in the Query Library.
          enum:
          - dashboards
          - report_templates
          - scripts
          - playbooks
          - xql_library
        object_id:
          type: string
          minLength: 1
          description: |-
            Unique identifier of the object, as a string. For example, `"60"` for a dashboard.

            - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI.
            - Playbooks and scripts: Use the `id` field of the playbook or script.
    AclObjectGetAccessResponse:
      type: object
      description: Access settings of the object.
      properties:
        reply:
          type: object
          description: Access settings of the object.
          additionalProperties: false
          required:
          - general_access
          - access_entries
          properties:
            general_access:
              type: string
              enum:
              - Restricted
              - Public
              description: General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.
            access_entries:
              type: array
              items:
                "$ref": "#/components/schemas/AclObjectAccessEntry"
              description: Every principal with access to the object and its role, including the owner.
    AclObjectAccessEntry:
      type: object
      description: The role of a single principal on the object.
      additionalProperties: false
      required:
      - principal_id
      - principal_type
      - role
      properties:
        principal_id:
          type: string
          description: |-
            Identifier of the principal. The format depends on `principal_type`:

            - `User`: The user's email address, as returned in `user_email` by **List all users**.
            - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**.
            - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
        principal_type:
          type: string
          enum:
          - User
          - User Group
          - API Key
          description: Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
        role:
          type: string
          enum:
          - Viewer
          - Editor
          - Owner
          description: |-
            Role of the principal on the object.

            - `Owner`: Full control, including deleting the object and managing its access.
            - `Editor`: Can view and edit the object.
            - `Viewer`: Can view the object.
    AclObjectErrorResponse:
      type: object
      description: Error returned by the object access control APIs.
      properties:
        reply:
          type: object
          description: Error details.
          properties:
            err_code:
              type: string
              description: |-
                Error code. Codes specific to these APIs:

                | Code | HTTP status | Meaning |
                |---|---|---|
                | `ACL_PAPI_001` | 404 | The object was not found. |
                | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. |
                | `ACL_PAPI_003` | 500 | The change could not be applied. |
                | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. |
                | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. |
                | `ACL_PAPI_006` | 400 | The specified user cannot own the object. |
                | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              nullable: true
              description: Additional information about the error, if any.
```

## Set the general access of an object

> Sets the general access of a single object.\
> \
> - `Public`: Every user whose role grants access to this type of object can view the object.\
> - `Restricted`: Only the principals in the object's access entries, including the owner, can access the object.\
> \
> Changing the general access does not change the object's access entries.\
> \
> The calling API key must have the **Access Management** permission (`access_management_action`). It must also have permission to view the object and to change its general access. Whether owners and editors can change general access depends on the granular access settings of the tenant.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/object/set_general_access":
    post:
      tags:
      - Objects
      summary: Set the general access of an object
      description: |-
        Sets the general access of a single object.

        - `Public`: Every user whose role grants access to this type of object can view the object.
        - `Restricted`: Only the principals in the object's access entries, including the owner, can access the object.

        Changing the general access does not change the object's access entries.

        The calling API key must have the **Access Management** permission (`access_management_action`). It must also have permission to view the object and to change its general access. Whether owners and editors can change general access depends on the granular access settings of the tenant.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: setObjectGeneralAccess
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        required: true
        description: Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/AclObjectSetGeneralAccessRequest"
      responses:
        '200':
          description: The request succeeded.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectStatusResponse"
        '400':
          description: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '401':
          description: Unauthorized access. The calling API key or its ID is missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '403':
          description: Forbidden. The calling API key lacks the Access Management permission or cannot change the general access of the object, or the object is a system object.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '404':
          description: Not found. No object of the specified type exists with the specified ID.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
        '500':
          description: Internal server error. An unexpected error occurred.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
components:
  schemas:
    AclObjectSetGeneralAccessRequest:
      type: object
      description: Request body for setting the general access of an object.
      additionalProperties: false
      required:
      - object_type
      - object_id
      - general_access
      properties:
        object_type:
          type: string
          description: |-
            Type of the object. The value is case-insensitive.

            - `dashboards`: Dashboards.
            - `report_templates`: Report templates.
            - `scripts`: Automation scripts.
            - `playbooks`: Playbooks.
            - `xql_library`: Saved queries in the Query Library.
          enum:
          - dashboards
          - report_templates
          - scripts
          - playbooks
          - xql_library
        object_id:
          type: string
          minLength: 1
          description: |-
            Unique identifier of the object, as a string. For example, `"60"` for a dashboard.

            - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI.
            - Playbooks and scripts: Use the `id` field of the playbook or script.
        general_access:
          type: string
          enum:
          - Restricted
          - Public
          description: General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.
    AclObjectStatusResponse:
      type: object
      description: Result of the operation.
      properties:
        reply:
          type: object
          description: Result of the operation.
          required:
          - status
          properties:
            status:
              type: string
              enum:
              - Success
              description: Always `Success` when the request succeeds.
    AclObjectErrorResponse:
      type: object
      description: Error returned by the object access control APIs.
      properties:
        reply:
          type: object
          description: Error details.
          properties:
            err_code:
              type: string
              description: |-
                Error code. Codes specific to these APIs:

                | Code | HTTP status | Meaning |
                |---|---|---|
                | `ACL_PAPI_001` | 404 | The object was not found. |
                | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. |
                | `ACL_PAPI_003` | 500 | The change could not be applied. |
                | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. |
                | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. |
                | `ACL_PAPI_006` | 400 | The specified user cannot own the object. |
                | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              nullable: true
              description: Additional information about the error, if any.
```

