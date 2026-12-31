# Outpost Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-onboarding/outpost-management, xdr-api/cloud-onboarding/outpost-management, cortex-cloud-api/cloud-onboarding/outpost-management

[only XSIAM XDR]

Use these APIs to create or edit templates for onboarding outposts.

[/only]

[only CLOUD]

APIs for creating and editing outpost scan environment templates.

[/only]

## Create an outpost template

[only XSIAM]

> Create a template to onboard an outpost. Define the custom resource tags you want associated with the outpost and Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex.\
> \
> \*\*Regions:\*\* Use \`regions\` to deploy the outpost in selected regions only. If you omit \`regions\`, the outpost is deployed in all supported regions. To change the regions later, use \`POST /public\_api/v1/cloud\_onboarding/edit\_outpost\`.\
> \
> \*\*GCP Gov outpost:\*\* To scan GCP Assured Workloads with outpost scan, deploy an outpost with \`cloud\_provider\` set to \`GCP\` and \`cloud\_partition\` set to \`GOV\` in a dedicated GCP account. Then set \`scan\_mode\` to \`OUTPOST\` and \`scan\_env\_id\` to the outpost ID when you onboard. When you edit the instance with \`POST /public\_api/v1/cloud\_onboarding/edit\_instance\`, pass the outpost ID in \`scan\_env\_id\`.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Create a template to onboard an outpost. Define the custom resource tags you want associated with the outpost and Cortex generates an authentication template to establish trust to the CSP and grant permissions to Cortex.\
> \
> \*\*Regions:\*\* Use \`regions\` to deploy the outpost in selected regions only. If you omit \`regions\`, the outpost is deployed in all supported regions. To change the regions later, use \`POST /public\_api/v1/cloud\_onboarding/edit\_outpost\`.\
> \
> \*\*GCP Gov outpost:\*\* To scan GCP Assured Workloads with outpost scan, deploy an outpost with \`cloud\_provider\` set to \`GCP\` and \`cloud\_partition\` set to \`GOV\` in a dedicated GCP account. Then set \`scan\_mode\` to \`OUTPOST\` and \`scan\_env\_id\` to the outpost ID when you onboard. When you edit the instance with \`POST /public\_api/v1/cloud\_onboarding/edit\_instance\`, pass the outpost ID in \`scan\_env\_id\`.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Outpost management`

**POST** `/public_api/v1/cloud_onboarding/create_outpost_template` (postCreateOutpostTemplate)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateOutpostTemplateRequestData`
Responses:
- 200: Successful Response
  - `CreateOutpostResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `CreateOutpostTemplateRequestData` (object)
  - `request_data` (object)
    - `app_registration_mode` (string, default `cortex_managed`, enum: cortex_managed, customer_managed): Controls whether Cortex creates and manages the Azure AD app registration used by the outpost, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`. - `cortex_managed`: (Default) Cortex automatically creates and manages the Azure AD app registration required for the outpost to authenticate with Azure. - `customer_managed`: You provide an existing Azure AD app registration. Use this when your organization's security policies require you to control app registrations. When set to `customer_managed`, you must also provide `customer_app_client_id` and `customer_sp_object_id`.
    - `cloud_partition` (string, default `COMMERCIAL`, enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, required, enum: AWS, AZURE, GCP, OCI): The cloud service provider for which to create the outpost template. Valid values include: - `AWS` - `AZURE` - `GCP` - `OCI`
    - `custom_resources_tags` (array of `CustomResourceTag`, required): A list of key-value tags applied to the cloud resources that Cortex creates in your CSP account as part of the outpost deployment (such as IAM roles and storage resources). These tags help you identify and manage Cortex-managed resources in your cloud environment.
    - `customer_app_client_id` (string, default ``): The client ID (application ID) of your existing Azure AD app registration to use for the outpost. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_sp_object_id` (string, default ``): The object ID of the service principal associated with your Azure AD app registration. Required when `app_registration_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_agentless_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for agentless disk scanning. Required when `uami_mode` is `customer_managed` and agentless disk scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_dspm_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for Data Security Posture Management (DSPM) scanning. Required when `uami_mode` is `customer_managed` and DSPM is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_proxy_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for the outpost proxy component, which handles secure communication between the outpost and Cortex. Required when `uami_mode` is `customer_managed`. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_registry_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for container registry scanning. Required when `uami_mode` is `customer_managed` and registry scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `customer_uami_serverless_id` (string, default ``): The resource ID of your existing Azure User-Assigned Managed Identity to use for serverless function scanning. Required when `uami_mode` is `customer_managed` and serverless scanning is enabled. Must be a valid Azure GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Only applicable when `cloud_provider` is `AZURE`.
    - `instance_name` (string, maxLength 255, default ``): An optional display name for the outpost. If not provided, Cortex auto-generates a name based on the account details. Maximum 255 characters.
    - `regions` (array of string, minItems 1, items minLength 1): The regions in which to deploy the outpost. If omitted, the outpost is deployed in all supported regions. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions` for the same `cloud_provider` and `cloud_partition`. An empty list, duplicate regions, or invalid regions return a validation error.
    - `uami_mode` (string, default `cortex_managed`, enum: cortex_managed, customer_managed): Controls whether Cortex creates and manages the User-Assigned Managed Identities (UAMIs) used by the outpost for each security capability, or whether you provide your own. Only applicable when `cloud_provider` is `AZURE`. - `cortex_managed`: (Default) Cortex automatically creates and manages the UAMIs required for each enabled security capability. - `customer_managed`: You provide existing UAMIs for each capability. Use this when your organization requires control over managed identity assignments. When set to `customer_managed`, provide the relevant `customer_uami_*` fields for each capability you want to enable.
- `CreateOutpostResponse` (object)
  - `reply` (object): The main payload of the response, containing a link to download the outpost template
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.

## Edit an outpost

[only XSIAM]

> Edit the custom resource tags and regions of the specified outpost. If you change the tags or regions, Cortex generates an updated outpost template that you must deploy in your CSP. If you omit \`regions\`, the current regions are kept.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Edit the custom resource tags and regions of the specified outpost. If you change the tags or regions, Cortex generates an updated outpost template that you must deploy in your CSP. If you omit \`regions\`, the current regions are kept.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Outpost management`

**POST** `/public_api/v1/cloud_onboarding/edit_outpost` (postEditOutpost)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `EditOutpostRequestData`
Responses:
- 200: Successful Response
  - `EditOutpostResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `EditOutpostRequestData` (object)
  - `request_data` (object, required)
    - `custom_resources_tags` (array of `CustomResourceTag`, required): The key-value tags to apply to the cloud resources that Cortex creates for the outpost. Replaces the current tags.
    - `id` (string, required, minLength 1): The outpost ID to edit.
    - `regions` (array of string, minItems 1, items minLength 1): The regions in which to deploy the outpost. Replaces the current list. If omitted, the current regions are kept. Changing the regions generates an updated outpost template that you must deploy in your CSP. Get the valid values from `POST /public_api/v1/cloud_onboarding/list_regions`.
- `EditOutpostResponse` (object)
  - `reply` (object)
    - `automated` (object)
      - `link` (string)
      - `tracking_guid` (string)
    - `manual` (object)
      - `TF/ARM` (string)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
- `CustomResourceTag` (object)
  - `key` (string, minLength 1): The key of the custom resource tag.
  - `value` (string): The value of the custom resource tag.

## Get all or filtered outposts

[only XSIAM]

> Get a list of all or filtered outposts.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Get a list of all or filtered outposts.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `Outpost management`

[only XSIAM XDR]

**POST** `/public_api/v1/cloud_onboarding/get_outposts` (postGetOutposts)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filter_data` (object)
    - `filter` (object)
      - `OR` (array of object)
        - `SEARCH_FIELD` (string)
        - `SEARCH_TYPE` (string)
        - `SEARCH_VALUE` (string)
    - `paging` (object)
      - `from` (integer)
      - `to` (integer)
    - `sort` (array of object)
      - `FIELD` (string)
      - `ORDER` (string)
Responses:
- 200: OK
  - `reply` (object)
    - `DATA` (array of object)
      - `cloud_partition` (string)
      - `cloud_provider` (string)
      - `created_at` (string)
      - `outpost_id` (string)
      - `type` (string)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)

[/only]

[only CLOUD]

**POST** `/public_api/v1/cloud_onboarding/get_outposts` (postGetOutposts)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `filter_data` (object)
    - `filter` (object)
      - `OR` (array of object)
        - `SEARCH_FIELD` (string)
        - `SEARCH_TYPE` (string)
        - `SEARCH_VALUE` (string)
    - `paging` (object)
      - `from` (integer)
      - `to` (integer)
    - `sort` (array of object)
      - `FIELD` (string)
      - `ORDER` (string)
Responses:
- 200: OK
  - `reply` (object)
    - `DATA` (array of object)
      - `cloud_partition` (string)
      - `cloud_provider` (string)
      - `created_at` (string)
      - `outpost_id` (string)
      - `type` (string)
    - `FILTER_COUNT` (integer)
    - `TOTAL_COUNT` (integer)
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

[/only]
