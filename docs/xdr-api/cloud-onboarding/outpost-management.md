# Outpost Management

Path: Cortex XDR 6.x APIs > Cloud Onboarding > Outpost Management
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/cloud-onboarding/outpost-management
Server: https://api-yourfqdn
API version: Cortex XDR 6.0
Use these APIs to create or edit templates for onboarding outposts.

## Create an outpost template

> Create a template to onboard an outpost. Define the custom resource tags you want associated with the outpost and Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex.\
> \
> **Regions:** Use `regions` to deploy the outpost in selected regions only. If you omit `regions`, the outpost is deployed in all supported regions. To change the regions later, use `POST /public_api/v1/cloud_onboarding/edit_outpost`.\
> \
> **GCP Gov outpost:** To scan GCP Assured Workloads with outpost scan, deploy an outpost with `cloud_provider` set to `GCP` and `cloud_partition` set to `GOV` in a dedicated GCP account. Then set `scan_mode` to `OUTPOST` and `scan_env_id` to the outpost ID when you onboard. When you edit the instance with `POST /public_api/v1/cloud_onboarding/edit_instance`, pass the outpost ID in `scan_env_id`.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/create_outpost_template":
    post:
      summary: Create an outpost template
      operationId: postCreateOutpostTemplate
      description: |-
        Create a template to onboard an outpost. Define the custom resource tags you want associated with the outpost and Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex.

        **Regions:** Use `regions` to deploy the outpost in selected regions only. If you omit `regions`, the outpost is deployed in all supported regions. To change the regions later, use `POST /public_api/v1/cloud_onboarding/edit_outpost`.

        **GCP Gov outpost:** To scan GCP Assured Workloads with outpost scan, deploy an outpost with `cloud_provider` set to `GCP` and `cloud_partition` set to `GOV` in a dedicated GCP account. Then set `scan_mode` to `OUTPOST` and `scan_env_id` to the outpost ID when you onboard. When you edit the instance with `POST /public_api/v1/cloud_onboarding/edit_instance`, pass the outpost ID in `scan_env_id`.

        **Required license:** Cortex Cloud Posture Management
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
              "$ref": "#/components/schemas/CreateOutpostTemplateRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CreateOutpostResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Outpost management
components:
  schemas:
    CreateOutpostTemplateRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - cloud_provider
          - custom_resources_tags
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - AZURE
              - GCP
              - OCI
              description: |-
                The cloud service provider for which to create the outpost template. Valid values include:

                - `AWS`
                - `AZURE`
                - `GCP`
                - `OCI`
            cloud_partition:
              type: string
              enum:
              - COMMERCIAL
              - GOV
              default: COMMERCIAL
              description: |-
                Whether the CSP environment is `COMMERCIAL` or `GOV`:
                - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
                - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
            custom_resources_tags:
              type: array
              description: A list of key-value tags applied to the cloud resources that Cortex creates in your CSP account as part of the outpost deployment (such as IAM roles and storage resources). These tags help you identify and manage Cortex-managed resources in your cloud environment.
              items:
                "$ref": "#/components/schemas/CustomResourceTag"
            instance_name:
              type: string
              maxLength: 255
              default: ''
              description: An optional display name for the outpost. If not provided, Cortex auto-generates a name based on the account details. Maximum 255 characters.
            app_registration_mode:
              type: string
              enum:
              - cortex_managed
              - customer_managed
              default: cortex_managed
              description: |-
                Controls whether Cortex creates and manages the Azure AD app registration used by the outpost, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`.

                - `cortex_managed`: (Default) Cortex automatically creates and manages the Azure AD app registration required for the outpost to authenticate with Azure.
                - `customer_managed`: You provide an existing Azure AD app registration. Use this when your organization's security policies require you to control app registrations. When set to `customer_managed`, you must also provide `customer_app_client_id` and `customer_sp_object_id`.
            customer_app_client_id:
              type: string
              default: ''
              description: The client ID (application ID) of your existing Azure AD app registration to use for the outpost. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            customer_sp_object_id:
              type: string
              default: ''
              description: The object ID of the service principal associated with your Azure AD app registration. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            uami_mode:
              type: string
              enum:
              - cortex_managed
              - customer_managed
              default: cortex_managed
              description: |-
                Controls whether Cortex creates and manages the User-Assigned Managed Identities (UAMIs) used by the outpost for each security capability, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`.

                - `cortex_managed`: (Default) Cortex automatically creates and manages the UAMIs required for each enabled security capability.
                - `customer_managed`: You provide existing UAMIs for each capability. Use this when your organization requires control over managed identity assignments. When set to `customer_managed`, provide the relevant `customer_uami_*` fields for each capability you want to enable.
            customer_uami_agentless_id:
              type: string
              default: ''
              description: The resource ID of your existing Azure User-Assigned Managed Identity to use for agentless disk scanning. Required when `uami_mode` is `customer_managed` and agentless disk scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            customer_uami_dspm_id:
              type: string
              default: ''
              description: The resource ID of your existing Azure User-Assigned Managed Identity to use for Data Security Posture Management (DSPM) scanning. Required when `uami_mode` is `customer_managed` and DSPM is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            customer_uami_registry_id:
              type: string
              default: ''
              description: The resource ID of your existing Azure User-Assigned Managed Identity to use for container registry scanning. Required when `uami_mode` is `customer_managed` and registry scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            customer_uami_serverless_id:
              type: string
              default: ''
              description: The resource ID of your existing Azure User-Assigned Managed Identity to use for serverless function scanning. Required when `uami_mode` is `customer_managed` and serverless scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            customer_uami_proxy_id:
              type: string
              default: ''
              description: The resource ID of your existing Azure User-Assigned Managed Identity to use for the outpost proxy component, which handles secure communication between the outpost and Cortex. Required when `uami_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
            regions:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
              description: The regions in which to deploy the outpost. If omitted, the outpost is deployed in all supported regions. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions` for the same `cloud_provider` and `cloud_partition`. An empty list, duplicate regions, or invalid regions return a validation error.
    CustomResourceTag:
      type: object
      properties:
        key:
          type: string
          description: The key of the custom resource tag.
          minLength: 1
        value:
          type: string
          description: The value of the custom resource tag.
    CreateOutpostResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing a link to download the outpost template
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

## Edit an outpost

> Edit the custom resource tags and regions of the specified outpost. If you change the tags or regions, Cortex generates an updated outpost template that you must deploy in your CSP. If you omit `regions`, the current regions are kept.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/edit_outpost":
    post:
      summary: Edit an outpost
      operationId: postEditOutpost
      description: |-
        Edit the custom resource tags and regions of the specified outpost. If you change the tags or regions, Cortex generates an updated outpost template that you must deploy in your CSP. If you omit `regions`, the current regions are kept.

        **Required license:** Cortex Cloud Posture Management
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
              "$ref": "#/components/schemas/EditOutpostRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/EditOutpostResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Outpost management
components:
  schemas:
    EditOutpostRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            id:
              type: string
              description: The outpost ID to edit.
              minLength: 1
            custom_resources_tags:
              type: array
              items:
                "$ref": "#/components/schemas/CustomResourceTag"
              description: The key-value tags to apply to the cloud resources that Cortex creates for the outpost. Replaces the current tags.
            regions:
              type: array
              minItems: 1
              uniqueItems: true
              items:
                type: string
                minLength: 1
              description: The regions in which to deploy the outpost. Replaces the current list. If omitted, the current regions are kept. Changing the regions generates an updated outpost template that you must deploy in your CSP. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions`.
          required:
          - id
          - custom_resources_tags
          additionalProperties: false
      required:
      - request_data
    CustomResourceTag:
      type: object
      properties:
        key:
          type: string
          description: The key of the custom resource tag.
          minLength: 1
        value:
          type: string
          description: The value of the custom resource tag.
    EditOutpostResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            automated:
              type: object
              properties:
                link:
                  type: string
                tracking_guid:
                  type: string
            manual:
              type: object
              properties:
                TF/ARM:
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

## Get all or filtered outposts

> Get a list of all or filtered outposts.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_outposts":
    post:
      summary: Get all or filtered outposts
      tags:
      - Outpost management
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      DATA:
                        type: array
                        items:
                          type: object
                          properties:
                            cloud_provider:
                              type: string
                            outpost_id:
                              type: string
                            created_at:
                              type: string
                            type:
                              type: string
                            cloud_partition:
                              type: string
                      FILTER_COUNT:
                        type: integer
                      TOTAL_COUNT:
                        type: integer
      operationId: postGetOutposts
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
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filter_data:
                      type: object
                      properties:
                        sort:
                          type: array
                          items:
                            type: object
                            properties:
                              FIELD:
                                type: string
                              ORDER:
                                type: string
                        filter:
                          type: object
                          properties:
                            OR:
                              type: array
                              items:
                                type: object
                                properties:
                                  SEARCH_FIELD:
                                    type: string
                                  SEARCH_TYPE:
                                    type: string
                                  SEARCH_VALUE:
                                    type: string
                        paging:
                          type: object
                          properties:
                            from:
                              type: integer
                            to:
                              type: integer
      description: |-
        Get a list of all or filtered outposts.

        **Required license:** Cortex Cloud Posture Management
```
