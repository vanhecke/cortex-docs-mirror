# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 7 of 17
## The EditInstanceResponse object

```yaml
components:
  schemas:
    EditInstanceResponse:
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
```

## The EnableDisableAccountRequestData object

```yaml
components:
  schemas:
    EnableDisableAccountRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - ids
          - instance_id
          - enable
          properties:
            ids:
              type: array
              description: List of account IDs to enable or disable.
              items:
                type: string
            instance_id:
              type: string
              description: The cloud instance ID where the cloud accounts should be disabled.
            enable:
              type: boolean
              description: Whether to enable (`true`) or disable (`false`) to specified accounts.
```

## The EnableDisableAccountResponse object

```yaml
components:
  schemas:
    EnableDisableAccountResponse:
      type: object
      properties:
        reply:
          type: object
```

## The GetAzureApprovedTenantsResponse object

```yaml
components:
  schemas:
    GetAzureApprovedTenantsResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing the Azure tenant ID and whether the tenant is approved.
```

## The CreateOutpostTemplateRequestData object

```yaml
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
```

## The CreateOutpostResponse object

```yaml
components:
  schemas:
    CreateOutpostResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing a link to download the outpost template
```

## The GetInstanceRequestData object

```yaml
components:
  schemas:
    GetInstanceRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - id
          properties:
            id:
              type: string
              description: The ID of the cloud instance of which you want to get the details.
```

## The GetInstanceDetailsResponse object

```yaml
components:
  schemas:
    GetInstanceDetailsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            id:
              type: string
            collector:
              type: string
            instance_name:
              type: string
            scope:
              type: string
            tags:
              type: array
              items:
                type: object
                properties:
                  key:
                    type: string
                  value:
                    type: string
            status:
              type: string
              description: Overall status of the cloud instance.
              enum:
              - CONNECTED
              - WARNING
              - ERROR
              - DISABLED
              - PENDING
            cloud_provider:
              type: string
              description: The cloud service provider.
              enum:
              - AWS
              - AZURE
              - GCP
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
            scan:
              type: object
              properties:
                scan_method:
                  type: string
                  description: The scan method used.
                  enum:
                  - MANAGED
                  - OUTPOST
                outpost_id:
                  type: string
                  description: The outpost ID. Only present when `scan_method` is `OUTPOST`.
            security_capabilities:
              type: array
              items:
                type: object
                properties:
                  name:
                    type: string
                  description:
                    type: string
                  status:
                    type: integer
                    description: 'Status of the security capability. One of: `0` (CONNECTED), `1` (WARNING), `2` (DISABLED), `3` (ERROR), `4` (NA).'
                    enum:
                    - 0
                    - 1
                    - 2
                    - 3
                    - 4
                  disabled_reason:
                    type: string
                    enum:
                    - NOT_PROVISIONED
                    - DISCOVERY_DISABLED
                    - MODULE_SCANNING_DISABLED
                    description: |-
                      Why a scan module capability is disabled. Returned only for the `ADS`, `DSPM`, `KUBERNETES_SECURITY`, and `REGISTRY` capabilities, and only when the capability is disabled for one of these reasons. When present, `status` is `2` (DISABLED).

                      - `NOT_PROVISIONED`: The capability isn't enabled in `additional_capabilities`.
                      - `DISCOVERY_DISABLED`: The instance is in onboard-only mode, so environment scanning is off.
                      - `MODULE_SCANNING_DISABLED`: The capability is provisioned, but scanning is disabled for the module in the instance `scan_config` (`enabled` is `false`).
            upgrade_available:
              type: boolean
            cloud_partition:
              type: string
              enum:
              - COMMERCIAL
              - GOV
            collection_configuration:
              type: string
              description: JSON-encoded string of the collection configuration for this cloud instance.
            additional_capabilities:
              type: string
              description: JSON-encoded string of the additional capabilities enabled for this cloud instance.
```

## The InstanceListItem object

```yaml
components:
  schemas:
    InstanceListItem:
      type: object
      description: A single cloud instance in the list response.
      properties:
        instance_id:
          type: string
          description: Unique identifier of the cloud instance
        cloud_provider:
          type: string
          enum:
          - AWS
          - GCP
          - AZURE
          - OCI
          - ALIBABA_CLOUD
          - IBM_CLOUD
        instance_name:
          type: string
          description: Display name of the cloud instance
        account_name:
          type: string
          nullable: true
          description: The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found.
        accounts:
          type: integer
          nullable: true
          description: Count of non-deleted accounts (integer, not an object)
        scope:
          type: string
          enum:
          - ORGANIZATION
          - ACCOUNT_GROUP
          - ACCOUNT
        scan_mode:
          type: string
          enum:
          - MANAGED
          - OUTPOST
        cloud_partition:
          type: string
          enum:
          - COMMERCIAL
          - GOV
          nullable: true
        creation_time:
          type: integer
          format: int64
          nullable: true
          description: Creation timestamp in epoch milliseconds
        custom_resources_tags:
          type: string
          description: JSON-encoded string of custom resource tags
        provisioning_method:
          type: string
          nullable: true
          enum:
          - TF
          - TF_M
          - CF
          - CF_M
          - GCDM
          - ARM
          - BICEP_M
          - MANUAL
        additional_capabilities:
          type: string
          description: JSON-encoded string of additional capabilities
        update_status:
          type: string
          nullable: true
          enum:
          - UP_TO_DATE
          - UPDATE_AVAILABLE
        is_pending_changes:
          type: integer
          nullable: true
          description: 0 (no pending changes) or 1 (has pending changes)
        status:
          type: string
          enum:
          - CONNECTED
          - WARNING
          - ERROR
          - DISABLED
          - PENDING
        outpost_id:
          type: string
          nullable: true
          description: ID of the associated outpost
```

## The ListInstancesRequestData object

```yaml
components:
  schemas:
    ListInstancesRequestData:
      type: object
      properties:
        request_data:
          type: object
          description: "Valid values for the sort field `FIELD` the filter field `SEARCH_FIELD` include:\n\n- `STATUS` \n- `PROVIDER` \n- `INSTANCE_NAME` \n- `SCOPE` \n- `SCAN_MODE` \n- `CREATION_TIME` \n- `OUTPOST_ID` \n- `AUTHENTICATION_METHOD` \n- `ID`"
          properties:
            filter_data:
              "$ref": "#/components/schemas/FilterData"
    FilterData:
      type: object
      properties:
        sort:
          type: array
          description: Sorting criteria for the results
          items:
            "$ref": "#/components/schemas/SortCriteria"
        paging:
          "$ref": "#/components/schemas/Paging"
        filter:
          description: Filter criteria for the results.
          oneOf:
          - "$ref": "#/components/schemas/AndPredicate"
          - "$ref": "#/components/schemas/OrPredicate"
          - type: object
    SortCriteria:
      type: object
      properties:
        FIELD:
          type: string
          description: The field to sort by.
        ORDER:
          type: string
          enum:
          - ASC
          - DESC
          description: Whether to sort in ascending (`ASC`) order or descending (`DESC`) order.
    Paging:
      type: object
      properties:
        from:
          type: integer
          description: The starting index for pagination.
          minimum: 0
        to:
          type: integer
          description: The ending index for pagination.
          minimum: 1
    AndPredicate:
      type: object
      properties:
        AND:
          type: array
          description: A list of filter criteria to be combined with AND logic
          items:
            "$ref": "#/components/schemas/FilterCriteria"
    FilterCriteria:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: 'Specifies the field to filter by. '
        SEARCH_TYPE:
          type: string
          description: Comparison operator to use with the filter.
        SEARCH_VALUE:
          description: The value to filter by.
          oneOf:
          - type: string
          - type: array
            items:
              type: string
    OrPredicate:
      type: object
      properties:
        OR:
          type: array
          description: A list of filter criteria to be combined with OR logic
          items:
            "$ref": "#/components/schemas/FilterCriteria"
```

