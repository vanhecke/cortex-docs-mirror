# Alert Notification Rules

Path: Cortex Cloud APIs > Cortex Cloud Alert Notification Rules > Alert Notification Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-cloud-alert-notification-rules/alert-notification-rules
Part: 10 of 10
## Delete an existing Alert Notification Rule

```yaml
security:
- Authorization: []
components:
  securitySchemes:
    Authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key. The key must have the RBAC permissions listed in the API description.
  responses:
    RuleDeleteSuccess:
      description: Successful deletion of Alert Notification Rule
      content:
        application/json:
          schema:
            type: 'null'
    RuleDeleteBadRequest:
      description: Bad request for rule delete call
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
      description: Unauthorized access due to lack of sufficient permissions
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
    InternalError:
      description: Internal server error. A unified status for API communication type errors.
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
                        type:
                        - string
                        - 'null'
                        description: Additional error details, if available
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
paths:
  "/platform/notifications/v1/rule/{rule_uuid}":
    delete:
      tags:
      - Alert Notification Rules
      description: Allows the user to delete an existing Alert Notification Rule by its unique identifier.
      parameters:
      - name: rule_uuid
        in: path
        required: true
        description: Full rule uuid of the Alert Notification Rule
        schema:
          type: string
      summary: Delete an existing Alert Notification Rule
      operationId: deleteRule
      responses:
        '204':
          "$ref": "#/components/responses/RuleDeleteSuccess"
        '400':
          "$ref": "#/components/responses/RuleDeleteBadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '500':
          "$ref": "#/components/responses/InternalError"
```

## Edit the status of an existing Alert Notification Rule

```yaml
security:
- Authorization: []
components:
  securitySchemes:
    Authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key. The key must have the RBAC permissions listed in the API description.
  schemas:
    RuleStatusUpdateRequest:
      type: object
      description: Enumerates the parameters required for updating the status of a rule
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - status
          properties:
            status:
              type: string
              enum:
              - enable
              - disable
              description: The new status of the rule.
      additionalProperties: false
  responses:
    RuleStatusUpdateSuccess:
      description: Alert Notification Rule status updated successfully
      content:
        application/json:
          schema:
            type: 'null'
    RuleStatusUpdateBadRequest:
      description: Bad request for rule status update call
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
      description: Unauthorized access due to lack of sufficient permissions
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
    InternalError:
      description: Internal server error. A unified status for API communication type errors.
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
                        type:
                        - string
                        - 'null'
                        description: Additional error details, if available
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
paths:
  "/platform/notifications/v1/update-rule-status/{rule_uuid}":
    patch:
      tags:
      - Alert Notification Rules
      description: This endpoint allows a user to modify a rule's status without requiring a full update. A user can either enable or disable an Alert Notification Rule.
      parameters:
      - name: rule_uuid
        in: path
        required: true
        description: Full rule uuid of the Alert Notification Rule
        schema:
          type: string
      summary: Edit the status of an existing Alert Notification Rule
      operationId: updateRuleStatus
      requestBody:
        description: Enumerates the JSON payload required to edit the status of an Alert Notification Rule
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/RuleStatusUpdateRequest"
      responses:
        '204':
          "$ref": "#/components/responses/RuleStatusUpdateSuccess"
        '400':
          "$ref": "#/components/responses/RuleStatusUpdateBadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '500':
          "$ref": "#/components/responses/InternalError"
```
