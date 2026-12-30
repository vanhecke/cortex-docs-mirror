# Models

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/models
Part: 4 of 4
## The AclObjectGetAccessResponse object

```yaml
components:
  schemas:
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
            - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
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
```

## The AclObjectSetGeneralAccessRequest object

```yaml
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
```

## The AclObjectAccessEntryUpdate object

```yaml
components:
  schemas:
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
            - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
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
```

## The AclObjectUpdateAccessEntriesRequest object

```yaml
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
            - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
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
```

## The AclObjectChangeOwnershipRequest object

```yaml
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
```

## The AclObjectStatusResponse object

```yaml
components:
  schemas:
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
```

## The AclObjectErrorResponse object

```yaml
components:
  schemas:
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
