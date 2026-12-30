# Objects

Path: Cortex XSIAM APIs > Identity and Access Management (IAM) > Objects
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/identity-and-access-management-iam/objects
Part: 3 of 3
## Grant, change, or revoke access to an object

> Sets the role of one or more principals on a single object. A principal is a user, a user group, or an API key principal.\
> \
> Only the principals listed in `access_entries` are changed. Principals that are not listed keep their current role.\
> \
> - To grant or change access, set `role` to `Viewer` or `Editor`.\
> - To revoke access, set `role` to `None`.\
> \
> You cannot use this endpoint to change the owner. If any entry refers to the current owner, the request fails with `ACL_PAPI_005` and no changes are applied. To transfer ownership, use **Change the owner of an object**.\
> \
> Every principal must be eligible to access the object type, for example its role must grant access to the relevant feature. Otherwise the request fails with `ACL_PAPI_002`.\
> \
> The calling API key must have permission to view and share the object. Whether owners and editors can share depends on the granular access settings of the tenant.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/object/update_access_entries":
    post:
      tags:
      - Objects
      summary: Grant, change, or revoke access to an object
      description: |-
        Sets the role of one or more principals on a single object. A principal is a user, a user group, or an API key principal.

        Only the principals listed in `access_entries` are changed. Principals that are not listed keep their current role.

        - To grant or change access, set `role` to `Viewer` or `Editor`.
        - To revoke access, set `role` to `None`.

        You cannot use this endpoint to change the owner. If any entry refers to the current owner, the request fails with `ACL_PAPI_005` and no changes are applied. To transfer ownership, use **Change the owner of an object**.

        Every principal must be eligible to access the object type, for example its role must grant access to the relevant feature. Otherwise the request fails with `ACL_PAPI_002`.

        The calling API key must have permission to view and share the object. Whether owners and editors can share depends on the granular access settings of the tenant.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: updateObjectAccessEntries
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
              "$ref": "#/components/schemas/AclObjectUpdateAccessEntriesRequest"
      responses:
        '200':
          description: The request succeeded.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectStatusResponse"
        '400':
          description: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported. Also returned when an entry refers to the current owner of the object.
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
          description: Forbidden. The calling API key cannot share the object, a principal is not eligible to access the object type, or the object is a system object.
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
    AclObjectUpdateAccessEntriesRequest:
      type: object
      description: Request body for changing the access entries of an object.
      additionalProperties: false
      required:
      - object_type
      - object_id
      - access_entries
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
        access_entries:
          type: array
          minItems: 1
          items:
            "$ref": "#/components/schemas/AclObjectAccessEntryUpdate"
          description: Role changes to apply. Principals that are not listed keep their current role.
    AclObjectAccessEntryUpdate:
      type: object
      description: A role change for a single principal.
      additionalProperties: false
      required:
      - principal_id
      - principal_type
      - role
      properties:
        principal_id:
          type: string
          minLength: 1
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
          - None
          description: Role to assign. Use `None` to revoke the principal's access. `Owner` is not allowed; use **Change the owner of an object** to transfer ownership.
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

## Change the owner of an object

> Transfers ownership of a single object to a user.\
> \
> - You can transfer ownership only to a user, not to a user group or an API key principal.\
> - The user must be eligible to own this object type, for example their role must grant access to the relevant feature.\
> - The previous owner loses the Owner role and keeps no access to the object unless it was shared with them separately, for example through a user group. This matches the behavior in the UI.\
> - If the user is already the owner, the request succeeds and nothing changes.\
> - You cannot transfer ownership of system objects.\
> \
> The calling API key must have an administrator role.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/object/change_ownership":
    post:
      tags:
      - Objects
      summary: Change the owner of an object
      description: |-
        Transfers ownership of a single object to a user.

        - You can transfer ownership only to a user, not to a user group or an API key principal.
        - The user must be eligible to own this object type, for example their role must grant access to the relevant feature.
        - The previous owner loses the Owner role and keeps no access to the object unless it was shared with them separately, for example through a user group. This matches the behavior in the UI.
        - If the user is already the owner, the request succeeds and nothing changes.
        - You cannot transfer ownership of system objects.

        The calling API key must have an administrator role.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: changeObjectOwnership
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
              "$ref": "#/components/schemas/AclObjectChangeOwnershipRequest"
      responses:
        '200':
          description: The request succeeded.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectStatusResponse"
        '400':
          description: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported. Also returned when the specified user cannot own the object.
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
          description: Forbidden. The calling API key does not have an administrator role, or the object is a system object.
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
          description: Internal server error. The ownership transfer could not be applied.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AclObjectErrorResponse"
components:
  schemas:
    AclObjectChangeOwnershipRequest:
      type: object
      description: Request body for changing the owner of an object.
      additionalProperties: false
      required:
      - object_type
      - object_id
      - user_id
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
        user_id:
          type: string
          minLength: 1
          description: Email address of the user who becomes the owner.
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
