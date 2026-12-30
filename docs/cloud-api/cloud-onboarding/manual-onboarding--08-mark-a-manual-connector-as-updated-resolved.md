# Manual Onboarding

Path: Cortex Cloud APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/manual-onboarding
Part: 8 of 10
## Mark a manual connector as updated/resolved

> Mark a manually-onboarded connector as updated and resolved by its connector ID. Call this endpoint after you have re-deployed the updated authentication template in your CSP following an edit operation. This signals to Cortex that the manual changes have been applied and clears the pending-update state on the connector.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/manual_update_and_resolve":
    post:
      tags:
      - Manual onboarding
      summary: Mark a manual connector as updated/resolved
      description: |-
        Mark a manually-onboarded connector as updated and resolved by its connector ID. Call this endpoint after you have re-deployed the updated authentication template in your CSP following an edit operation. This signals to Cortex that the manual changes have been applied and clears the pending-update state on the connector.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/ManualUpdateAndResolveRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BaseResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: manualUpdateAndResolve
components:
  schemas:
    ManualUpdateAndResolveRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            instance_id:
              type: string
              description: The connector GUID. Must be exactly 32 characters.
              minLength: 32
              maxLength: 32
          required:
          - instance_id
          description: Identifies the manually-onboarded connector to mark as updated/resolved. Call this after re-deploying the updated authentication template in your CSP.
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

## Resolve the relevant additional security capabilities for a connector

> Resolve the additional security capabilities available for a given cloud provider, scope, and partition combination, based on your tenant's license. Use this endpoint before onboarding to determine which `additional_capabilities` fields are valid for your configuration.\
> \
> The response returns two lists:\
> \
> - `additional_capabilities` — capability keys you can set to `true` in `InstanceAdditionalCapabilities` (for example `agentless_disk_scanning`, `registry_scanning`).\
> - `collection_configuration` — collection-configuration keys available for the connector (for example `audit_logs`).\
> \
> **CSP and license constraints apply.** For example, DSPM is not available for Azure in the `GOV` partition; OCI Standard license restricts which capabilities are allowed. See the overview for the full capability matrix.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/resolve_connector_security_capabilities":
    post:
      tags:
      - Manual onboarding
      summary: Resolve the relevant additional security capabilities for a connector
      description: |-
        Resolve the additional security capabilities available for a given cloud provider, scope, and partition combination, based on your tenant's license. Use this endpoint before onboarding to determine which `additional_capabilities` fields are valid for your configuration.

        The response returns two lists:

        - `additional_capabilities` — capability keys you can set to `true` in `InstanceAdditionalCapabilities` (for example `agentless_disk_scanning`, `registry_scanning`).
        - `collection_configuration` — collection-configuration keys available for the connector (for example `audit_logs`).

        **CSP and license constraints apply.** For example, DSPM is not available for Azure in the `GOV` partition; OCI Standard license restricts which capabilities are allowed. See the overview for the full capability matrix.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetRelevantAdditionalCapabilitiesRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetRelevantAdditionalCapabilitiesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: resolveConnectorSecurityCapabilities
components:
  schemas:
    GetRelevantAdditionalCapabilitiesRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - GCP
              - AZURE
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
              description: The cloud service provider.
            scope:
              type: string
              enum:
              - ORGANIZATION
              - ACCOUNT_GROUP
              - ACCOUNT
              description: The connector scope.
            cloud_partition:
              type: string
              enum:
              - COMMERCIAL
              - GOV
              description: The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
              default: COMMERCIAL
          required:
          - cloud_provider
          - scope
          description: Parameters that define the connector configuration to resolve capabilities for. The returned capability list is filtered by your tenant's license and the CSP/partition/scope combination.
    GetRelevantAdditionalCapabilitiesResponse:
      type: object
      properties:
        reply:
          type: object
          description: The available additional capabilities and collection-configuration keys for the given provider/scope, based on the tenant's license.
          properties:
            additional_capabilities:
              type: array
              description: List of available capability keys.
              items:
                type: string
            collection_configuration:
              type: array
              description: List of available collection-configuration keys (for example audit_logs). Omitted when none are available.
              items:
                type: string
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

## Get the fields required to connect a deployed template

> Get the list of fields you must provide to `create_custom_connector` to manually connect a pending cloud instance. Use this endpoint when you deployed a Cortex-generated authentication template but its notification didn't reach Cortex, for example because your CSP environment is air-gapped or blocks outbound calls from the template.\
> \
> Manually connecting a cloud instance is part of onboarding with `create_instance_template`. It's separate from manual onboarding with the `MANUAL` provisioning method, where you create the CSP resources yourself.\
> \
> **Workflow:**\
> \
> 1. Call `POST /public_api/v1/cloud_onboarding/create_instance_template` to create a pending cloud instance and download its authentication template.\
> 2. Deploy the template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.\
> 3. Call this endpoint with the template ID to get the fields to provide.\
> 4. Call `POST /public_api/v1/cloud_onboarding/create_custom_connector` with the values from the template outputs.\
> \
> The template ID is the `id` of the pending cloud instance. To find it, call `POST /public_api/v1/cloud_onboarding/get_instances` and look for the instance with status `PENDING`.\
> \
> **How to read the response:**\
> \
> - `editable: true` fields are required in the `create_custom_connector` request.\
> - `editable: false` fields are set by Cortex. Any value you send for them is ignored.\
> - **Exceptions:** `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id` are returned with `editable: false`, but `create_custom_connector` accepts them. If the field's `value` is `null` or empty, you must provide it. If the field has a value, Cortex uses that value and ignores the value you send.\
> - `scope` shows where to place the value in the request. Fields with no `scope` or an empty `scope` go at the root of `request_data`. A `scope` of `credentials` goes in the `credentials` object. A `scope` of `resources_data` goes directly in the `resources_data` object. A `scope` such as `resources_data.outpost_scanner` goes in a nested object, `resources_data.outpost_scanner.<name>`.\
> - The `provisioning_method` field lists the allowed values for the template in `options`.\
> \
> The fields returned depend on the CSP, scope, and security capabilities of the template.\
> \
> **CSP support:** AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_custom_template_fields":
    post:
      tags:
      - Manual onboarding
      summary: Get the fields required to connect a deployed template
      description: |-
        Get the list of fields you must provide to `create_custom_connector` to manually connect a pending cloud instance. Use this endpoint when you deployed a Cortex-generated authentication template but its notification didn't reach Cortex, for example because your CSP environment is air-gapped or blocks outbound calls from the template.

        Manually connecting a cloud instance is part of onboarding with `create_instance_template`. It's separate from manual onboarding with the `MANUAL` provisioning method, where you create the CSP resources yourself.

        **Workflow:**

        1. Call `POST /public_api/v1/cloud_onboarding/create_instance_template` to create a pending cloud instance and download its authentication template.
        2. Deploy the template in your CSP. If your environment blocks outbound calls from the template, remove the callback notification resource first.
        3. Call this endpoint with the template ID to get the fields to provide.
        4. Call `POST /public_api/v1/cloud_onboarding/create_custom_connector` with the values from the template outputs.

        The template ID is the `id` of the pending cloud instance. To find it, call `POST /public_api/v1/cloud_onboarding/get_instances` and look for the instance with status `PENDING`.

        **How to read the response:**

        - `editable: true` fields are required in the `create_custom_connector` request.
        - `editable: false` fields are set by Cortex. Any value you send for them is ignored.
        - **Exceptions:** `organization_id`, `resources_data.client_id`, and `resources_data.customer_object_id` are returned with `editable: false`, but `create_custom_connector` accepts them. If the field's `value` is `null` or empty, you must provide it. If the field has a value, Cortex uses that value and ignores the value you send.
        - `scope` shows where to place the value in the request. Fields with no `scope` or an empty `scope` go at the root of `request_data`. A `scope` of `credentials` goes in the `credentials` object. A `scope` of `resources_data` goes directly in the `resources_data` object. A `scope` such as `resources_data.outpost_scanner` goes in a nested object, `resources_data.outpost_scanner.<name>`.
        - The `provisioning_method` field lists the allowed values for the template in `options`.

        The fields returned depend on the CSP, scope, and security capabilities of the template.

        **CSP support:** AWS, Azure, GCP, OCI, Alibaba Cloud, and IBM Cloud.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetCustomTemplateFieldsRequestData"
        description: The ID of the pending cloud instance (template) whose fields to return.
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
      operationId: getCustomTemplateFields
components:
  schemas:
    GetCustomTemplateFieldsRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            template_id:
              type: string
              minLength: 32
              maxLength: 32
              description: The ID of the pending cloud instance (template) created by `create_instance_template`. Must be exactly 32 characters.
          description: Identifies the pending cloud instance whose template fields to return.
          required:
          - template_id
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

