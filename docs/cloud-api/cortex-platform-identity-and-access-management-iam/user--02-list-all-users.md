# User

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > User
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/user
Part: 2 of 3
## List all users

```yaml
paths:
  "/platform/iam/v1/user":
    get:
      tags:
      - User
      summary: List all users
      description: 'This endpoint retrieves a list of all users and their respective properties.  Note: the ''role_name'' field refers to the ''pretty_name'' attribute from the Roles APIs and the direct role assigned to the user, not roles inherited through groups.'
      operationId: listUsers
      responses:
        '200':
          description: Successfully retrieved users
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      type: object
                  metadata:
                    "$ref": "#/components/schemas/Metadata"
                required:
                - data
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    Metadata:
      type: object
      description: Metadata for the response
      additionalProperties: true
  responses:
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
    UnauthorizedImproperPermissions:
      description: 'Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.'
      content:
        application/json:
          schema:
            type: object
            properties:
              reply:
                type: object
                properties:
                  err_msg:
                    type: string
                  err_extra:
                    type: string
                  err_code:
                    type: integer
                  metadata:
                    type: object
                required:
                - err_msg
                - metadata
            required:
            - reply
    InternalError:
      description: Internal server error. A unified status for API communication type errors.
```

## Create an SSO user

> Creates an SSO (IdP) user on the current tenant. The user must be assigned a role, either directly via `role_id` or through at least one group in `user_groups` that has an assigned role. At least one of `role_id` or `user_groups` is required. The Account Admin role cannot be assigned through this API. \
> \
>  If the SSO user already exists on another tenant, only the membership in the current tenant is added. The email address is case-insensitive. The response lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).

```yaml
paths:
  "/public_api/v1/iam/user":
    post:
      tags:
      - User
      operationId: createSsoUser
      summary: Create an SSO user
      description: "Creates an SSO (IdP) user on the current tenant. The user must be assigned a role, either directly via `role_id` or through at least one group in `user_groups` that has an assigned role. At least one of `role_id` or `user_groups` is required. The Account Admin role cannot be assigned through this API. \n\n If the SSO user already exists on another tenant, only the membership in the current tenant is added. The email address is case-insensitive. The response lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`)."
      requestBody:
        description: The fields to create an SSO user
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SsoUserCreateRequest"
      responses:
        '200':
          "$ref": "#/components/responses/SsoUserCreatedSuccess"
        '400':
          "$ref": "#/components/responses/CreateBadRequest"
        '403':
          "$ref": "#/components/responses/CreateForbidden"
        '409':
          "$ref": "#/components/responses/CreateConflict"
        '422':
          "$ref": "#/components/responses/CreateValidationError"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
components:
  schemas:
    SsoUserCreateRequest:
      type: object
      description: Request body for creating an SSO user. At least one of `role_id` or `user_groups` is required.
      additionalProperties: false
      required:
      - user_email
      - user_first_name
      - user_last_name
      properties:
        user_email:
          type: string
          format: email
          minLength: 1
          maxLength: 256
          description: Email address of the SSO user. Must be a valid email address. Case-insensitive.
        user_first_name:
          type: string
          minLength: 1
          maxLength: 256
          description: 'First name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \'
        user_last_name:
          type: string
          minLength: 1
          maxLength: 256
          description: 'Last name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \'
        role_id:
          type: string
          nullable: true
          minLength: 1
          maxLength: 256
          description: ID of the role to assign to the user directly, as returned in the `role_id` field of GET /platform/iam/v1/role (for example `investigation`). This is the role ID, not the display name (`pretty_name`, for example `Investigator`). The Account Admin role is not allowed.
        user_groups:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
          description: IDs of the user groups to add the user to (as returned by GET /platform/iam/v1/user-group). If `role_id` is not provided, at least one of these groups must have an assigned role.
      anyOf:
      - required:
        - role_id
        properties:
          role_id:
            type: string
      - required:
        - user_groups
    SsoUserCreateResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - user
          properties:
            user:
              "$ref": "#/components/schemas/SsoUser"
    SsoUser:
      type: object
      properties:
        user_email:
          type: string
          format: email
          description: Email address of the user (lowercase).
        user_first_name:
          type: string
          description: First name of the user.
        user_last_name:
          type: string
          description: Last name of the user.
        role_id:
          type: string
          nullable: true
          description: ID of the role assigned directly to the user (as sent in the request), or null if the role is inherited only from user groups.
        user_type:
          type: string
          description: Type of the user.
        groups:
          type: array
          items:
            "$ref": "#/components/schemas/SsoUserGroup"
          description: Lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
    SsoUserGroup:
      type: object
      properties:
        group_id:
          type: string
          description: Unique identifier of the user group.
        group_name:
          type: string
          description: Name of the user group.
    ErrorResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - err_code
          - err_msg
          properties:
            err_code:
              type: integer
              description: Error code; equals the HTTP status code.
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              nullable: true
              description: Additional details about the error.
  responses:
    SsoUserCreatedSuccess:
      description: The SSO user was created successfully.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/SsoUserCreateResponse"
    CreateBadRequest:
      description: Create bad request.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    CreateForbidden:
      description: Forbidden.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    CreateConflict:
      description: Conflict.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    CreateValidationError:
      description: Request body validation failed.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    RateLimited:
      description: Too many requests.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Unexpected server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
```

## Delete an SSO user

> Deletes an SSO (IdP) user from the current tenant. A JSON request body is REQUIRED even though this is a DELETE request. Only SSO (IdP) users can be deleted through this API. The user is removed from the current tenant only; memberships in other tenants are not affected. \
> \
>  Account Admin users and the last admin user on the tenant cannot be deleted.

```yaml
paths:
  "/public_api/v1/iam/user":
    delete:
      tags:
      - User
      operationId: deleteSsoUser
      summary: Delete an SSO user
      description: "Deletes an SSO (IdP) user from the current tenant. A JSON request body is REQUIRED even though this is a DELETE request. Only SSO (IdP) users can be deleted through this API. The user is removed from the current tenant only; memberships in other tenants are not affected. \n\n Account Admin users and the last admin user on the tenant cannot be deleted."
      requestBody:
        description: The fields to delete an SSO user
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SsoUserDeleteRequest"
      responses:
        '200':
          "$ref": "#/components/responses/SsoUserDeletedSuccess"
        '400':
          "$ref": "#/components/responses/DeleteBadRequest"
        '403':
          "$ref": "#/components/responses/DeleteForbidden"
        '404':
          "$ref": "#/components/responses/DeleteNotFound"
        '422':
          "$ref": "#/components/responses/DeleteValidationError"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
components:
  schemas:
    SsoUserDeleteRequest:
      type: object
      description: Request body for deleting an SSO user.
      additionalProperties: false
      required:
      - user_email
      properties:
        user_email:
          type: string
          format: email
          minLength: 1
          maxLength: 256
          description: Email address of the SSO user. Must be a valid email address. Case-insensitive.
    SsoUserDeleteResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - message
          properties:
            message:
              type: string
              description: Success confirmation message.
    ErrorResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - err_code
          - err_msg
          properties:
            err_code:
              type: integer
              description: Error code; equals the HTTP status code.
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              nullable: true
              description: Additional details about the error.
  responses:
    SsoUserDeletedSuccess:
      description: The SSO user was deleted successfully.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/SsoUserDeleteResponse"
    DeleteBadRequest:
      description: Bad request.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    DeleteForbidden:
      description: Forbidden.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    DeleteNotFound:
      description: The user does not exist on this tenant.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    DeleteValidationError:
      description: Request body validation failed.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    RateLimited:
      description: Too many requests.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Unexpected server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
```

## Get user

```yaml
paths:
  "/platform/iam/v1/user/{user_email}":
    get:
      tags:
      - User
      summary: Get user
      description: 'This endpoint retrieves a user and its respective properties. Note: the ''role_name'' field refers to the ''pretty_name'' attribute from the Roles APIs, not the unique role identifier.'
      parameters:
      - name: user_email
        in: path
        description: Full email of the user
        required: true
        schema:
          type: string
      operationId: getUserByEmail
      responses:
        '200':
          description: Successfully retrieved user
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: object
                  metadata:
                    "$ref": "#/components/schemas/Metadata"
                required:
                - data
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    Metadata:
      type: object
      description: Metadata for the response
      additionalProperties: true
  responses:
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
    UnauthorizedImproperPermissions:
      description: 'Unauthorized access due to lack of sufficient permissions. This includes Instance Administrator privilege escalation errors: non-admin API keys cannot assign, modify, or delete entities that have the Instance Administrator role.'
      content:
        application/json:
          schema:
            type: object
            properties:
              reply:
                type: object
                properties:
                  err_msg:
                    type: string
                  err_extra:
                    type: string
                  err_code:
                    type: integer
                  metadata:
                    type: object
                required:
                - err_msg
                - metadata
            required:
            - reply
    InternalError:
      description: Internal server error. A unified status for API communication type errors.
```

