# General
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-onboarding/general, xdr-api/cloud-onboarding/general, cortex-cloud-api/cloud-onboarding/general

[only XSIAM XDR]

These APIs are for general management.

[/only]

[only CLOUD]

Utility APIs for listing supported regions and retrieving identifiers.

[/only]

## Get available regions for a CSP

[only XSIAM]

> Get a list of all available regions for the specified cloud service provider.\
> \
> For GCP, the \`GOV\` partition returns the same region names as \`COMMERCIAL\`, because GCP Assured Workloads regions use the commercial region names.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> Get a list of all available regions for the specified cloud service provider.\
> \
> For GCP, the \`GOV\` partition returns the same region names as \`COMMERCIAL\`, because GCP Assured Workloads regions use the commercial region names.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `General`

**POST** `/public_api/v1/cloud_onboarding/list_regions` (postListRegions)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `ListCloudProviderRegionsRequestData`
Responses:
- 200: Successful Response
  - `ListCloudProviderRegionsResponse`
- 422: Invalid Client Request Error
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

Schemas:
- `ListCloudProviderRegionsRequestData` (object)
  - `request_data` (object)
    - `cloud_partition` (default `COMMERCIAL`, enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
    - `cloud_provider` (string, enum: AWS, AZURE, GCP, OCI, ALIBABA_CLOUD, IBM_CLOUD): The cloud service provider for which you want to list the regions.
- `ListCloudProviderRegionsResponse` (object)
  - `reply` (array of object)
    - `name` (string): Name of the CSP region.
    - `type` (string)
    - `value` (string)
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message

## Get approved Azure tenants

[only XSIAM]

> In order to onboard an Azure tenant to Cortex, Cortex must first be added as an enterprise-approved application on the tenant. Get a list of all the Azure tenants that are already enterprise-approved.\
> \
> \*\*Required license:\*\* In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

[/only]

[only XDR CLOUD]

> In order to onboard an Azure tenant to Cortex must first be added as an enterprise-approved application on the tenant. Get a list of all the Azure tenants that are already enterprise-approved.\
> \
> \*\*Required license:\*\* Cortex

[/only]

Server: `https://api-yourfqdn`

Tag `General`

[only XSIAM XDR]

**POST** `/public_api/v1/cloud_onboarding/get_azure_approved_tenants` (postGetAzureApprovedTenants)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `cloud_partition` (enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments for compatibility with FedRAMP-certified tenants.
Responses:
- 200: Successful Response
  - `GetAzureApprovedTenantsResponse`
- 500: Internal Server Error
  - `BaseError`

[/only]

[only CLOUD]

**POST** `/public_api/v1/cloud_onboarding/get_azure_approved_tenants` (postGetAzureApprovedTenants)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `cloud_partition` (enum: COMMERCIAL, GOV): Whether the CSP environment is `COMMERCIAL` or `GOV`: - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure. - `GOV`: Government cloud environments for compatibility with FedRAMP-certified tenants.
Responses:
- 200: Successful Response
  - `GetAzureApprovedTenantsResponse`
- 400: Bad Request
  - `BaseError`
- 500: Internal Server Error
  - `BaseError`

[/only]

Schemas:
- `GetAzureApprovedTenantsResponse` (object)
  - `reply` (object): The main payload of the response, containing the Azure tenant ID and whether the tenant is approved.
- `BaseError` (object)
  - `reply` (object)
    - `err_code` (string): Error code
    - `err_extra` (string): Extra information about the error
    - `err_msg` (string): Error message
