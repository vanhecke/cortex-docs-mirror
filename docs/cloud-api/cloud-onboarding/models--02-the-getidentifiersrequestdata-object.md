# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 2 of 17
## The GetIdentifiersRequestData object

```yaml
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
```

## The GetIdentifiersResponse object

```yaml
components:
  schemas:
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
```

## The ListCloudProviderRegionsRequestData object

```yaml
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
```

## The ListCloudProviderRegionsResponse object

```yaml
components:
  schemas:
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
```

## The EnableDisableInstanceRequestData object

```yaml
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
```

## The EnableDisableInstancesResponse object

```yaml
components:
  schemas:
    EnableDisableInstancesResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
```

## The DeleteInstanceRequestData object

```yaml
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
```

## The EditOutpostRequestData object

```yaml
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
```

## The BaseResponse object

```yaml
components:
  schemas:
    BaseResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
```

## The CreateInstanceTemplateRequestData object

