# Manual Onboarding

Path: Cortex XSIAM APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/manual-onboarding
Part: 11 of 11
## Apply a pending edit to a manually connected cloud instance

> Apply a pending edit to a cloud instance after you deploy the updated authentication template, when the template's notification doesn't reach Cortex.\
> \
> Provide a value in `resources_data` for every field with `editable: true` and a `resources_data` scope returned by `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields`, nested by the scope path. The provisioning method, credentials, and account details of the cloud instance don't change.\
> \
> **Errors:**\
> \
> - `400` if a required `resources_data` field is missing. The error message lists the missing fields.\
> - `422` if the request has unknown fields, or the cloud instance doesn't exist or has no pending edit.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/edit_custom_connector":
    post:
      tags:
      - Manual onboarding
      summary: Apply a pending edit to a manually connected cloud instance
      description: |-
        Apply a pending edit to a cloud instance after you deploy the updated authentication template, when the template's notification doesn't reach Cortex.

        Provide a value in `resources_data` for every field with `editable: true` and a `resources_data` scope returned by `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields`, nested by the scope path. The provisioning method, credentials, and account details of the cloud instance don't change.

        **Errors:**

        - `400` if a required `resources_data` field is missing. The error message lists the missing fields.
        - `422` if the request has unknown fields, or the cloud instance doesn't exist or has no pending edit.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/EditCustomConnectorRequestData"
        description: The cloud instance ID and the values from the updated template outputs.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/EditCustomConnectorResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: editCustomConnector
components:
  schemas:
    EditCustomConnectorRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            id:
              type: string
              minLength: 1
              description: The ID of the cloud instance with a pending edit.
            resources_data:
              type: object
              additionalProperties: true
              description: 'Fields with `editable: true` and a `resources_data.<module>` scope, nested by the scope path.'
          description: The cloud instance ID and the values from the updated template outputs.
          required:
          - id
          additionalProperties: false
      required:
      - request_data
    EditCustomConnectorResponse:
      type: object
      properties:
        reply:
          type: object
          nullable: true
          description: Empty on success.
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: string
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: string
              description: Extra information about the error
  responses:
    BadRequest:
      description: Bad Request
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    ValidationError:
      description: Invalid Client Request Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
```
