# Objects
Applies to: XSIAM XDR CLOUD
src: xsiam-api/identity-and-access-management-iam/objects, xdr-api/identity-and-access-management-iam/objects, cortex-cloud-api/cortex-platform-identity-and-access-management-iam/objects

Operations for managing who can access objects such as dashboards, report templates, scripts, playbooks, and saved queries.

## Get the access settings of an object

[only XSIAM]

> Returns the general access setting of an object and the role of every principal that has access to it, including the owner. A principal is a user, a user group, or an API key principal.\
> \
> The calling API key must have permission to share the object.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Returns the general access setting of an object and the role of every principal that has access to it, including the owner. A principal is a user, a user group, or an API key principal.\
> \
> The calling API key must have permission to share the object.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Returns the general access setting of an object and the role of every principal that has access to it, including the owner. A principal is a user, a user group, or an API key principal.\
> \
> The calling API key must have permission to share the object.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0010]

Tag `Objects`

**POST** `/public_api/v1/object/get_access` (getObjectAccess)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.:
- `AclObjectGetAccessRequest`
Responses:
- 200: The access settings of the object.
  - `AclObjectGetAccessResponse`
- 400: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported.
  - `AclObjectErrorResponse`
- 401: Unauthorized access. The calling API key or its ID is missing or invalid.
  - `AclObjectErrorResponse`
- 403: Forbidden. The calling API key cannot share the object, or the object is a system object whose access is managed by the system.
  - `AclObjectErrorResponse`
- 404: Not found. No object of the specified type exists with the specified ID.
  - `AclObjectErrorResponse`
- 500: Internal server error. An unexpected error occurred.
  - `AclObjectErrorResponse`

Schemas:
- `AclObjectGetAccessRequest` (object): Request body for getting the access settings of an object.
  - Request body for getting the access settings of an object.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.
- `AclObjectGetAccessResponse` (object): Access settings of the object.
  - Access settings of the object.
  - `reply` (object): Access settings of the object.
    - `access_entries` (array of `AclObjectAccessEntry`, required): Every principal with access to the object and its role, including the owner.
    - `general_access` (string, required, enum: Restricted, Public): General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.
- `AclObjectErrorResponse` (object): Error returned by the object access control APIs.
  - Error returned by the object access control APIs.
  - `reply` (object): Error details.
    - `err_code` (string): Error code. Codes specific to these APIs: | Code | HTTP status | Meaning | |---|---|---| | `ACL_PAPI_001` | 404 | The object was not found. | | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. | | `ACL_PAPI_003` | 500 | The change could not be applied. | | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. | | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. | | `ACL_PAPI_006` | 400 | The specified user cannot own the object. | | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
    - `err_extra` (string): Additional information about the error, if any.
    - `err_msg` (string): Error message.
- `AclObjectAccessEntry` (object): The role of a single principal on the object.
  - The role of a single principal on the object.
  - `principal_id` (string, required): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, Owner): Role of the principal on the object. - `Owner`: Full control, including deleting the object and managing its access. - `Editor`: Can view and edit the object. - `Viewer`: Can view the object.

## Set the general access of an object

[only XSIAM]

> Sets the general access of a single object.\
> \
> \- \`Public\`: Every user whose role grants access to this type of object can view the object.\
> \- \`Restricted\`: Only the principals in the object's access entries, including the owner, can access the object.\
> \
> Changing the general access does not change the object's access entries.\
> \
> The calling API key must have the \*\*Access Management\*\* permission (\`access\_management\_action\`). It must also have permission to view the object and to change its general access. Whether owners and editors can change general access depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Sets the general access of a single object.\
> \
> \- \`Public\`: Every user whose role grants access to this type of object can view the object.\
> \- \`Restricted\`: Only the principals in the object's access entries, including the owner, can access the object.\
> \
> Changing the general access does not change the object's access entries.\
> \
> The calling API key must have the \*\*Access Management\*\* permission (\`access\_management\_action\`). It must also have permission to view the object and to change its general access. Whether owners and editors can change general access depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Sets the general access of a single object.\
> \
> \- \`Public\`: Every user whose role grants access to this type of object can view the object.\
> \- \`Restricted\`: Only the principals in the object's access entries, including the owner, can access the object.\
> \
> Changing the general access does not change the object's access entries.\
> \
> The calling API key must have the \*\*Access Management\*\* permission (\`access\_management\_action\`). It must also have permission to view the object and to change its general access. Whether owners and editors can change general access depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0010]

Tag `Objects`

**POST** `/public_api/v1/object/set_general_access` (setObjectGeneralAccess)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.:
- `AclObjectSetGeneralAccessRequest`
Responses:
- 200: The request succeeded.
  - `AclObjectStatusResponse`
- 400: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported.
  - `AclObjectErrorResponse`
- 401: Unauthorized access. The calling API key or its ID is missing or invalid.
  - `AclObjectErrorResponse`
- 403: Forbidden. The calling API key lacks the Access Management permission or cannot change the general access of the object, or the object is a system object.
  - `AclObjectErrorResponse`
- 404: Not found. No object of the specified type exists with the specified ID.
  - `AclObjectErrorResponse`
- 500: Internal server error. An unexpected error occurred.
  - `AclObjectErrorResponse`

Schemas:
- `AclObjectSetGeneralAccessRequest` (object): Request body for setting the general access of an object.
  - Request body for setting the general access of an object.
  - `general_access` (string, required, enum: Restricted, Public): General access of the object. `Public` lets every user whose role grants access to this type of object view it. `Restricted` limits access to the principals in the object's access entries, including the owner.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.
- `AclObjectStatusResponse` (object): Result of the operation.
  - Result of the operation.
  - `reply` (object): Result of the operation.
    - `status` (string, required, enum: Success): Always `Success` when the request succeeds.
- `AclObjectErrorResponse` (object): Error returned by the object access control APIs.
  - Error returned by the object access control APIs.
  - `reply` (object): Error details.
    - `err_code` (string): Error code. Codes specific to these APIs: | Code | HTTP status | Meaning | |---|---|---| | `ACL_PAPI_001` | 404 | The object was not found. | | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. | | `ACL_PAPI_003` | 500 | The change could not be applied. | | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. | | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. | | `ACL_PAPI_006` | 400 | The specified user cannot own the object. | | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
    - `err_extra` (string): Additional information about the error, if any.
    - `err_msg` (string): Error message.

## Grant, change, or revoke access to an object

[only XSIAM]

> Sets the role of one or more principals on a single object. A principal is a user, a user group, or an API key principal.\
> \
> Only the principals listed in \`access\_entries\` are changed. Principals that are not listed keep their current role.\
> \
> \- To grant or change access, set \`role\` to \`Viewer\` or \`Editor\`.\
> \- To revoke access, set \`role\` to \`None\`.\
> \
> You cannot use this endpoint to change the owner. If any entry refers to the current owner, the request fails with \`ACL\_PAPI\_005\` and no changes are applied. To transfer ownership, use \*\*Change the owner of an object\*\*.\
> \
> Every principal must be eligible to access the object type, for example its role must grant access to the relevant feature. Otherwise the request fails with \`ACL\_PAPI\_002\`.\
> \
> The calling API key must have permission to view and share the object. Whether owners and editors can share depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Sets the role of one or more principals on a single object. A principal is a user, a user group, or an API key principal.\
> \
> Only the principals listed in \`access\_entries\` are changed. Principals that are not listed keep their current role.\
> \
> \- To grant or change access, set \`role\` to \`Viewer\` or \`Editor\`.\
> \- To revoke access, set \`role\` to \`None\`.\
> \
> You cannot use this endpoint to change the owner. If any entry refers to the current owner, the request fails with \`ACL\_PAPI\_005\` and no changes are applied. To transfer ownership, use \*\*Change the owner of an object\*\*.\
> \
> Every principal must be eligible to access the object type, for example its role must grant access to the relevant feature. Otherwise the request fails with \`ACL\_PAPI\_002\`.\
> \
> The calling API key must have permission to view and share the object. Whether owners and editors can share depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Sets the role of one or more principals on a single object. A principal is a user, a user group, or an API key principal.\
> \
> Only the principals listed in \`access\_entries\` are changed. Principals that are not listed keep their current role.\
> \
> \- To grant or change access, set \`role\` to \`Viewer\` or \`Editor\`.\
> \- To revoke access, set \`role\` to \`None\`.\
> \
> You cannot use this endpoint to change the owner. If any entry refers to the current owner, the request fails with \`ACL\_PAPI\_005\` and no changes are applied. To transfer ownership, use \*\*Change the owner of an object\*\*.\
> \
> Every principal must be eligible to access the object type, for example its role must grant access to the relevant feature. Otherwise the request fails with \`ACL\_PAPI\_002\`.\
> \
> The calling API key must have permission to view and share the object. Whether owners and editors can share depends on the granular access settings of the tenant.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0010]

Tag `Objects`

**POST** `/public_api/v1/object/update_access_entries` (updateObjectAccessEntries)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.:
- `AclObjectUpdateAccessEntriesRequest`
Responses:
- 200: The request succeeded.
  - `AclObjectStatusResponse`
- 400: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported. Also returned when an entry refers to the current owner of the object.
  - `AclObjectErrorResponse`
- 401: Unauthorized access. The calling API key or its ID is missing or invalid.
  - `AclObjectErrorResponse`
- 403: Forbidden. The calling API key cannot share the object, a principal is not eligible to access the object type, or the object is a system object.
  - `AclObjectErrorResponse`
- 404: Not found. No object of the specified type exists with the specified ID.
  - `AclObjectErrorResponse`
- 500: Internal server error. An unexpected error occurred.
  - `AclObjectErrorResponse`

Schemas:
- `AclObjectUpdateAccessEntriesRequest` (object): Request body for changing the access entries of an object.
  - Request body for changing the access entries of an object.
  - `access_entries` (array of `AclObjectAccessEntryUpdate`, required, minItems 1): Role changes to apply. Principals that are not listed keep their current role.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.
- `AclObjectStatusResponse` (object): Result of the operation.
  - Result of the operation.
  - `reply` (object): Result of the operation.
    - `status` (string, required, enum: Success): Always `Success` when the request succeeds.
- `AclObjectErrorResponse` (object): Error returned by the object access control APIs.
  - Error returned by the object access control APIs.
  - `reply` (object): Error details.
    - `err_code` (string): Error code. Codes specific to these APIs: | Code | HTTP status | Meaning | |---|---|---| | `ACL_PAPI_001` | 404 | The object was not found. | | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. | | `ACL_PAPI_003` | 500 | The change could not be applied. | | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. | | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. | | `ACL_PAPI_006` | 400 | The specified user cannot own the object. | | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
    - `err_extra` (string): Additional information about the error, if any.
    - `err_msg` (string): Error message.
- `AclObjectAccessEntryUpdate` (object): A role change for a single principal.
  - A role change for a single principal.
  - `principal_id` (string, required, minLength 1): Identifier of the principal. The format depends on `principal_type`: - `User`: The user's email address, as returned in `user_email` by **List all users**. - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**. - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
  - `principal_type` (string, required, enum: User, User Group, API Key): Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
  - `role` (string, required, enum: Viewer, Editor, None): Role to assign. Use `None` to revoke the principal's access. `Owner` is not allowed; use **Change the owner of an object** to transfer ownership.

## Change the owner of an object

[only XSIAM]

> Transfers ownership of a single object to a user.\
> \
> \- You can transfer ownership only to a user, not to a user group or an API key principal.\
> \- The user must be eligible to own this object type, for example their role must grant access to the relevant feature.\
> \- The previous owner loses the Owner role and keeps no access to the object unless it was shared with them separately, for example through a user group. This matches the behavior in the UI.\
> \- If the user is already the owner, the request succeeds and nothing changes.\
> \- You cannot transfer ownership of system objects.\
> \
> The calling API key must have an administrator role.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Transfers ownership of a single object to a user.\
> \
> \- You can transfer ownership only to a user, not to a user group or an API key principal.\
> \- The user must be eligible to own this object type, for example their role must grant access to the relevant feature.\
> \- The previous owner loses the Owner role and keeps no access to the object unless it was shared with them separately, for example through a user group. This matches the behavior in the UI.\
> \- If the user is already the owner, the request succeeds and nothing changes.\
> \- You cannot transfer ownership of system objects.\
> \
> The calling API key must have an administrator role.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Transfers ownership of a single object to a user.\
> \
> \- You can transfer ownership only to a user, not to a user group or an API key principal.\
> \- The user must be eligible to own this object type, for example their role must grant access to the relevant feature.\
> \- The previous owner loses the Owner role and keeps no access to the object unless it was shared with them separately, for example through a user group. This matches the behavior in the UI.\
> \- If the user is already the owner, the request succeeds and nothing changes.\
> \- You cannot transfer ownership of system objects.\
> \
> The calling API key must have an administrator role.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0010]

Tag `Objects`

**POST** `/public_api/v1/object/change_ownership` (changeObjectOwnership)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): Identifies the object and the change to apply. Send the fields at the top level of the body; do not wrap them in `request_data`.:
- `AclObjectChangeOwnershipRequest`
Responses:
- 200: The request succeeded.
  - `AclObjectStatusResponse`
- 400: Bad request. The request body is invalid, for example a required field is missing, an unknown field is present, or `object_type` is not supported. Also returned when the specified user cannot own the object.
  - `AclObjectErrorResponse`
- 401: Unauthorized access. The calling API key or its ID is missing or invalid.
  - `AclObjectErrorResponse`
- 403: Forbidden. The calling API key does not have an administrator role, or the object is a system object.
  - `AclObjectErrorResponse`
- 404: Not found. No object of the specified type exists with the specified ID.
  - `AclObjectErrorResponse`
- 500: Internal server error. The ownership transfer could not be applied.
  - `AclObjectErrorResponse`

Schemas:
- `AclObjectChangeOwnershipRequest` (object): Request body for changing the owner of an object.
  - Request body for changing the owner of an object.
  - `object_id` (string, required, minLength 1): Unique identifier of the object, as a string. For example, `"60"` for a dashboard. - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI. - Playbooks and scripts: Use the `id` field of the playbook or script.
  - `object_type` (string, required, enum: dashboards, report_templates, scripts, playbooks, xql_library): Type of the object. The value is case-insensitive. - `dashboards`: Dashboards. - `report_templates`: Report templates. - `scripts`: Automation scripts. - `playbooks`: Playbooks. - `xql_library`: Saved queries in the Query Library.
  - `user_id` (string, required, minLength 1): Email address of the user who becomes the owner.
- `AclObjectStatusResponse` (object): Result of the operation.
  - Result of the operation.
  - `reply` (object): Result of the operation.
    - `status` (string, required, enum: Success): Always `Success` when the request succeeds.
- `AclObjectErrorResponse` (object): Error returned by the object access control APIs.
  - Error returned by the object access control APIs.
  - `reply` (object): Error details.
    - `err_code` (string): Error code. Codes specific to these APIs: | Code | HTTP status | Meaning | |---|---|---| | `ACL_PAPI_001` | 404 | The object was not found. | | `ACL_PAPI_002` | 403 | The calling API key does not have permission to perform this action on the object, or a principal is not eligible to access the object type. | | `ACL_PAPI_003` | 500 | The change could not be applied. | | `ACL_PAPI_004` | 403 | Ownership of system objects cannot be transferred. | | `ACL_PAPI_005` | 400 | The owner's access cannot be changed with **Grant, change, or revoke access to an object**. | | `ACL_PAPI_006` | 400 | The specified user cannot own the object. | | `ACL_PAPI_007` | 403 | The object is a system object whose access is managed by the system. |
    - `err_extra` (string): Additional information about the error, if any.
    - `err_msg` (string): Error message.
