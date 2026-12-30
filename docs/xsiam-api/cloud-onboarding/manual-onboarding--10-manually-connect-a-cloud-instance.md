# Manual Onboarding

Path: Cortex XSIAM APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/manual-onboarding
Part: 10 of 11
## Manually connect a cloud instance

> Manually connect a pending cloud instance after you deploy its Cortex-generated authentication template and the template's notification doesn't reach Cortex. Provide the values from the template outputs for every field that `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` returns with `editable: true`.\
> \
> **Where to place each field:**\
> \
> - Fields with no `scope` or an empty `scope` (`account_id`, `organization_id`, `account_group`, `account_name`, `csp_org_id`) go at the root of `request_data`.\
> - Fields with a `credentials` scope go in the `credentials` object.\
> - Fields with a `resources_data` scope go directly in the `resources_data` object. For example, a field named `service_account_email` with the scope `resources_data` is sent as `resources_data.service_account_email`.\
> - Fields with a `resources_data.<module>` scope go in `resources_data`, nested by the scope path. For example, a field named `sqs_url` with the scope `resources_data.audit_logs_without_cloud_trail` is sent as `resources_data.audit_logs_without_cloud_trail.sqs_url`. If you send a module field without its module key, the field is reported as missing.\
> \
> Values you send for fields that are not editable are ignored, with these exceptions: `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id`. If `get_custom_template_fields` returns one of these fields with an empty `value`, you must provide it. If it returns a value, Cortex uses that value.\
> \
> **Supported `provisioning_method` values:**\
> \
> | CSP | Allowed values |\
> |---|---|\
> | AWS | `CF`, or `TF` for the `ACCOUNT` scope only |\
> | Azure | `TF`, `ARM` |\
> | GCP | `TF` |\
> | OCI | `TF` |\
> | Alibaba Cloud | `TF` |\
> | IBM Cloud | `TF` |\
> \
> Use a value from the `options` list of the `provisioning_method` field in the `get_custom_template_fields` response. The `MANUAL` provisioning method isn't supported by this endpoint. For manual onboarding with your own CSP resources, use `POST /public_api/v1/cloud_onboarding/create_instance`.\
> \
> **Errors:**\
> \
> - `400` if a required field is missing (the error message lists the missing fields), the provisioning method isn't supported for the CSP and scope, or the provisioning method is `MANUAL`.\
> - `422` if the request has unknown fields or invalid values, or the template ID doesn't exist.\
> \
> **CSP support:** AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/create_custom_connector":
    post:
      tags:
      - Manual onboarding
      summary: Manually connect a cloud instance
      description: |-
        Manually connect a pending cloud instance after you deploy its Cortex-generated authentication template and the template's notification doesn't reach Cortex. Provide the values from the template outputs for every field that `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` returns with `editable: true`.

        **Where to place each field:**

        - Fields with no `scope` or an empty `scope` (`account_id`, `organization_id`, `account_group`, `account_name`, `csp_org_id`) go at the root of `request_data`.
        - Fields with a `credentials` scope go in the `credentials` object.
        - Fields with a `resources_data` scope go directly in the `resources_data` object. For example, a field named `service_account_email` with the scope `resources_data` is sent as `resources_data.service_account_email`.
        - Fields with a `resources_data.<module>` scope go in `resources_data`, nested by the scope path. For example, a field named `sqs_url` with the scope `resources_data.audit_logs_without_cloud_trail` is sent as `resources_data.audit_logs_without_cloud_trail.sqs_url`. If you send a module field without its module key, the field is reported as missing.

        Values you send for fields that are not editable are ignored, with these exceptions: `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id`. If `get_custom_template_fields` returns one of these fields with an empty `value`, you must provide it. If it returns a value, Cortex uses that value.

        **Supported `provisioning_method` values:**

        | CSP | Allowed values |
        |---|---|
        | AWS | `CF`, or `TF` for the `ACCOUNT` scope only |
        | Azure | `TF`, `ARM` |
        | GCP | `TF` |
        | OCI | `TF` |
        | Alibaba Cloud | `TF` |
        | IBM Cloud | `TF` |

        Use a value from the `options` list of the `provisioning_method` field in the `get_custom_template_fields` response. The `MANUAL` provisioning method isn't supported by this endpoint. For manual onboarding with your own CSP resources, use `POST /public_api/v1/cloud_onboarding/create_instance`.

        **Errors:**

        - `400` if a required field is missing (the error message lists the missing fields), the provisioning method isn't supported for the CSP and scope, or the provisioning method is `MANUAL`.
        - `422` if the request has unknown fields or invalid values, or the template ID doesn't exist.

        **CSP support:** AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CreateCustomConnectorRequestData"
        description: The template ID, provisioning method, and the values from the deployed template outputs.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CreateCustomConnectorResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: createCustomConnector
components:
  schemas:
    CreateCustomConnectorRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            template_id:
              type: string
              minLength: 32
              maxLength: 32
              description: The ID of the pending cloud instance (template) that you deployed. Must be exactly 32 characters.
            provisioning_method:
              type: string
              enum:
              - CF
              - TF
              - ARM
              description: The method used to deploy the template. `CF` is CloudFormation (AWS only), `TF` is Terraform, and `ARM` is Azure Resource Manager (Azure only). On AWS, `TF` is supported for the `ACCOUNT` scope only.
            account_id:
              type: string
              description: The CSP account ID. Required when returned as editable by `get_custom_template_fields`.
            account_name:
              type: string
              description: The display name of the account.
            account_group:
              type: string
              description: The ID of the account group, for example the AWS organizational unit ID. Required for the `ACCOUNT_GROUP` scope when returned as editable.
            organization_id:
              type: string
              description: The CSP organization ID. Required for the `ORGANIZATION` scope when returned as editable.
            csp_org_id:
              type: string
              description: The CSP organization ID when it differs from `organization_id`. If omitted, `organization_id` is used.
            credentials:
              type: object
              additionalProperties: true
              description: Fields with a `credentials` scope, such as `role_arn` and `external_id` for AWS, or `region_name` for OCI. If the scope has more segments, such as `credentials.<name>`, nest the field by the scope path.
            resources_data:
              type: object
              additionalProperties: true
              description: 'Fields with a `resources_data` or `resources_data.<module>` scope. Place `resources_data` fields directly in this object, for example `{"service_account_email": "..."}`. Nest `resources_data.<module>` fields by the scope path, for example `{"outpost_scanner": {"outpost_scanner_role_arn": "arn:aws:iam::..."}}`.'
          description: The template ID, provisioning method, and the values from the deployed template outputs.
          required:
          - template_id
          - provisioning_method
          additionalProperties: false
      required:
      - request_data
    CreateCustomConnectorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            id:
              type: string
              description: The ID of the new cloud instance.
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

## Get the fields required to apply a pending edit

> Get the list of fields you must provide to `edit_custom_connector` to apply a pending edit to a manually connected cloud instance.\
> \
> **Workflow:**\
> \
> 1. Call `POST /public_api/v1/cloud_onboarding/edit_instance` to change the configuration of the cloud instance. Cortex generates an updated authentication template and marks the edit as pending.\
> 2. Deploy the updated template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.\
> 3. Call this endpoint with the cloud instance ID to get the fields to provide.\
> 4. Call `POST /public_api/v1/cloud_onboarding/edit_custom_connector` with the values from the template outputs.\
> \
> The response has the same structure as `get_custom_template_fields`. Fields that already exist on the cloud instance are returned with their current values and `editable: false`. Fields added by the edit, such as the outputs of a newly enabled security capability, are returned with `editable: true` and must be provided.\
> \
> Returns `422` if the cloud instance doesn't exist or has no pending edit.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_custom_connector_fields":
    post:
      tags:
      - Manual onboarding
      summary: Get the fields required to apply a pending edit
      description: |-
        Get the list of fields you must provide to `edit_custom_connector` to apply a pending edit to a manually connected cloud instance.

        **Workflow:**

        1. Call `POST /public_api/v1/cloud_onboarding/edit_instance` to change the configuration of the cloud instance. Cortex generates an updated authentication template and marks the edit as pending.
        2. Deploy the updated template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.
        3. Call this endpoint with the cloud instance ID to get the fields to provide.
        4. Call `POST /public_api/v1/cloud_onboarding/edit_custom_connector` with the values from the template outputs.

        The response has the same structure as `get_custom_template_fields`. Fields that already exist on the cloud instance are returned with their current values and `editable: false`. Fields added by the edit, such as the outputs of a newly enabled security capability, are returned with `editable: true` and must be provided.

        Returns `422` if the cloud instance doesn't exist or has no pending edit.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetCustomConnectorFieldsRequestData"
        description: The ID of the cloud instance whose pending edit fields to return.
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CustomFieldsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: getCustomConnectorFields
components:
  schemas:
    GetCustomConnectorFieldsRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            id:
              type: string
              minLength: 1
              description: The ID of the cloud instance with a pending edit.
          description: Identifies the cloud instance whose pending edit fields to return.
          required:
          - id
          additionalProperties: false
      required:
      - request_data
    CustomFieldsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            fields:
              type: array
              items:
                "$ref": "#/components/schemas/CustomField"
              description: 'The fields set by the authentication template, ordered by placement in the request: `provisioning_method`, root account fields, `credentials`, and then `resources_data` modules.'
    CustomField:
      type: object
      description: A field that is set by the deployed authentication template.
      properties:
        name:
          type: string
          description: The key to use for the field in the request.
        pretty_name:
          type: string
          description: The display name of the field.
        value:
          type: string
          nullable: true
          description: The current or Cortex-defined value of the field. `null` or an empty string means you must provide the value.
        scope:
          type: string
          description: Where to place the field in the request. Omitted, or an empty string, for fields that go at the root of `request_data`. `credentials` means the `credentials` object. `resources_data` means directly in the `resources_data` object. `resources_data.<module>` means a nested object in `resources_data` that follows the dot-separated path.
        editable:
          type: boolean
          description: "`true` if you must provide the value. `false` if the value is set by Cortex; any value you send is ignored."
        options:
          type: array
          items:
            "$ref": "#/components/schemas/CustomFieldOption"
          description: The allowed values for the field. Returned for the `provisioning_method` field only.
    CustomFieldOption:
      type: object
      description: An allowed value for the field.
      properties:
        name:
          type: string
          description: The value to send in the request.
        pretty_name:
          type: string
          description: The display name of the value.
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

