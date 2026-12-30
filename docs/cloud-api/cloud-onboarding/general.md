# General

Path: Cortex Cloud APIs > Cloud Onboarding > General
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/general
Server: https://api-yourfqdn
API version: Cortex Cloud
Utility APIs for listing supported regions and retrieving identifiers.

## Get available regions for a CSP

> Get a list of all available regions for the specified cloud service provider.\
> \
> For GCP, the `GOV` partition returns the same region names as `COMMERCIAL`, because GCP Assured Workloads regions use the commercial region names.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/list_regions":
    post:
      summary: Get available regions for a CSP
      operationId: postListRegions
      description: |-
        Get a list of all available regions for the specified cloud service provider.

        For GCP, the `GOV` partition returns the same region names as `COMMERCIAL`, because GCP Assured Workloads regions use the commercial region names.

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
              "$ref": "#/components/schemas/ListCloudProviderRegionsRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ListCloudProviderRegionsResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - General
components:
  schemas:
    ListCloudProviderRegionsRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - AZURE
              - GCP
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
              description: The cloud service provider for which you want to list the regions.
            cloud_partition:
              description: |-
                Whether the CSP environment is `COMMERCIAL` or `GOV`:
                - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
                - `GOV`: Government cloud environments: AWS GovCloud, Azure Government, and GCP Assured Workloads. Requires a FedRAMP-certified Cortex tenant. Not supported for OCI, Alibaba Cloud, or IBM Cloud. GCP Assured Workloads regions use the same names as commercial GCP regions.
              default: COMMERCIAL
              enum:
              - COMMERCIAL
              - GOV
    ListCloudProviderRegionsResponse:
      type: object
      properties:
        reply:
          type: array
          items:
            type: object
            properties:
              name:
                type: string
                description: Name of the CSP region.
              value:
                type: string
              type:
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

## Get approved Azure tenants

> In order to onboard an Azure tenant to Cortex, Cortex must first be added as an enterprise-approved application on the tenant. Get a list of all the Azure tenants that are already enterprise-approved.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_azure_approved_tenants":
    post:
      summary: Get approved Azure tenants
      operationId: postGetAzureApprovedTenants
      description: |-
        In order to onboard an Azure tenant to Cortex, Cortex must first be added as an enterprise-approved application on the tenant. Get a list of all the Azure tenants that are already enterprise-approved.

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
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetAzureApprovedTenantsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - General
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    cloud_partition:
                      enum:
                      - COMMERCIAL
                      - GOV
                      description: |-
                        Whether the CSP environment is `COMMERCIAL` or `GOV`:
                        - `COMMERCIAL`: (Default) Standard cloud deployment typically used for private and public sector organizations that do not require isolated government-specific infrastructure.
                        - `GOV`: Government cloud environments for compatibility with FedRAMP-certified tenants.
components:
  schemas:
    GetAzureApprovedTenantsResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing the Azure tenant ID and whether the tenant is approved.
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
