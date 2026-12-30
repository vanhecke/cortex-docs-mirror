# External Applications

Path: Cortex Cloud APIs > Cortex Cloud External Application Management > External Applications
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-cloud-external-application-management/external-applications
Part: 6 of 6
## Delete an application

````yaml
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
    ExternalApplicationDeleteSuccess:
      description: Successful deletion of External Application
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
                    description: Confirmation message.
    ExternalApplicationDeleteBadRequest:
      description: Bad request for external application delete call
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
    Unauthorized:
      description: Unauthorized access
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
    ExternalApplicationNotSupported:
      description: The External Applications APIs are not enabled for this tenant.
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
    InternalError:
      description: Internal server error. A unified status for API communication type errors. The ```err_extra``` field contains an operation-specific summary.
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
paths:
  "/platform/integration/v1/external-application/{application_type}/id/{application_id}":
    delete:
      summary: Delete an application
      operationId: deleteApplication
      description: Allows the user to delete an external application. Deletion is not permitted if the application is associated with an active notification rule.
      parameters:
      - name: application_id
        in: path
        required: true
        description: The unique identifier of the application.
        schema:
          type: string
      - name: application_type
        in: path
        required: true
        description: The application type of the specified application
        schema:
          type: string
          enum:
          - syslog
          - webhook
          - splunk
          - aws_sqs
          - aws_s3
          - aws_security_hub
      tags:
      - External Applications
      responses:
        '200':
          "$ref": "#/components/responses/ExternalApplicationDeleteSuccess"
        '400':
          "$ref": "#/components/responses/ExternalApplicationDeleteBadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/UnauthorizedImproperPermissions"
        '404':
          "$ref": "#/components/responses/ExternalApplicationNotSupported"
        '500':
          "$ref": "#/components/responses/InternalError"
````
