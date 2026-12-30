# User

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > User
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/user
Part: 3 of 3
## Edit an existing user

```yaml
paths:
  "/platform/iam/v1/user/{user_email}":
    patch:
      tags:
      - User
      summary: Edit an existing user
      description: This endpoint allows updating various user details. Please note that you must pass an empty string for the 'role_id' field if you are attempting to remove a role from a user. For the 'user_groups' field, please pass an empty list to remove user group associations for the provided user.
      operationId: editUser
      parameters:
      - name: user_email
        in: path
        description: Full email of the user
        required: true
        schema:
          type: string
      requestBody:
        description: The fields to update for the specified user
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/UserEditRequest"
      responses:
        '200':
          "$ref": "#/components/responses/UserEditedSuccess"
        '400':
          "$ref": "#/components/responses/UserEditedBadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    UserEditRequest:
      type: object
      description: Request object for editing an existing user
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data fields to update for the user
          properties:
            user_first_name:
              type: string
              description: The user's first name
              nullable: true
            user_last_name:
              type: string
              description: The user's last name
              nullable: true
            role_id:
              type: string
              description: The unique identifier of the role to assign to the user. Use an empty string to remove the role.
              nullable: true
            phone_number:
              type: string
              description: The user's contact phone number
              nullable: true
            status:
              type: string
              description: The user's account status (e.g., 'Active', 'Disabled')
              nullable: true
            is_hidden:
              type: boolean
              description: Whether the user should be hidden from certain UI views
              nullable: true
            user_groups:
              type: array
              items:
                type: string
              description: A list of unique identifiers for the groups the user belongs to. Use an empty list to remove all group associations.
              nullable: true
      additionalProperties: false
  responses:
    UserEditedSuccess:
      description: User edited successfully
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: object
                properties:
                  message:
                    type: string
                    description: Success message indicating the user was edited
                required:
                - message
            required:
            - data
    UserEditedBadRequest:
      description: Bad request for user edit call
      content:
        application/json:
          schema:
            type: object
            properties:
              data:
                type: object
                properties:
                  err_msg:
                    type: string
                    description: Error message describing the issue
                  metadata:
                    type: object
                    properties:
                      err_extra:
                        type: string
                        description: Additional error details
                      err_code:
                        type: integer
                        description: HTTP error code
                    required:
                    - err_extra
                    - err_code
                required:
                - err_msg
                - metadata
            required:
            - data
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
