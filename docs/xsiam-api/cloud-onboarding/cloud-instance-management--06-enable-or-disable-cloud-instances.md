# Cloud Instance Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Cloud Instance Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/cloud-instance-management
Part: 6 of 6
## Enable or disable cloud instances

> Enable or disable the cloud instances specified by their instance IDs. To obtain the instance IDs, use Get Instances.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/enable_disable_instance":
    post:
      summary: Enable or disable cloud instances
      operationId: postEnableDisableInstance
      description: |-
        Enable or disable the cloud instances specified by their instance IDs. To obtain the instance IDs, use [Get Instances](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/EnableDisableInstanceRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/EnableDisableInstancesResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Cloud instance management
components:
  schemas:
    EnableDisableInstanceRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - ids
          - enable
          properties:
            ids:
              type: array
              description: List of cloud instance IDs to enable/disable/
              items:
                type: string
            enable:
              type: boolean
              description: Whether to enable the cloud instances (`true`) or disable (`false`).
    EnableDisableInstancesResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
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

## Delete the specified cloud instances

> Delete the specified cloud instances.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/delete_instance":
    post:
      summary: Delete the specified cloud instances
      operationId: postDeleteInstance
      description: |-
        Delete the specified cloud instances.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DeleteInstanceRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BaseResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Cloud instance management
components:
  schemas:
    DeleteInstanceRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - ids
          properties:
            ids:
              type: array
              description: List of cloud instance IDs to delete.
              items:
                type: string
    BaseResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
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

## Get identifier roles for cloud instance

> List all of the identifiers roles for the cloud instance. In the UI, these details are listed under **Authorization details** of the cloud instance.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_identifiers":
    post:
      operationId: post-public_api-v1-cloud_onboarding-get_identifiers
      tags:
      - Cloud instance management
      summary: Get identifier roles for cloud instance
      description: |-
        List all of the identifiers roles for the cloud instance. In the UI, these details are listed under **Authorization details** of the cloud instance.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetIdentifiersRequestData"
              properties:
                request_data:
                  type: object
                  description: Request data wrapper
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetIdentifiersResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
components:
  schemas:
    GetIdentifiersRequestData:
      type: object
      required:
      - instance_id
      - cloud_provider
      properties:
        instance_id:
          type: string
          description: The cloud instance ID for which you want to list the authorization details.
        cloud_provider:
          type: string
          enum:
          - GCP
          description: The cloud service provider for which you want to list the authorization details.
    GetIdentifiersResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            cortex_discovery_role:
              type: string
              description: The Cortex discovery role identifier
            cortex_scan_platform_role:
              type: string
              description: The Cortex scan platform role identifier
            cortex_log_collection_role:
              type: string
              description: The Cortex log collection role identifier
            cortex_outpost_role:
              type: string
              description: The Cortex outpost role identifier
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
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
```
