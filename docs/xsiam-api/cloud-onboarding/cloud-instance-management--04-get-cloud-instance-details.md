# Cloud Instance Management

Path: Cortex XSIAM APIs > Cloud Onboarding > Cloud Instance Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/cloud-instance-management
Part: 4 of 6
## Get cloud instance details

> Get the configuration details of the specified cloud instance.\
> \
> For the `ADS`, `DSPM`, `KUBERNETES_SECURITY`, and `REGISTRY` security capabilities, the response includes a `disabled_reason` when the capability is disabled because it isn't provisioned, because the instance is in onboard-only mode, or because scanning is disabled for the module in the instance `scan_config`.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_instance_details":
    post:
      summary: Get cloud instance details
      operationId: postGetInstanceDetails
      description: |-
        Get the configuration details of the specified cloud instance.

        For the `ADS`, `DSPM`, `KUBERNETES_SECURITY`, and `REGISTRY` security capabilities, the response includes a `disabled_reason` when the capability is disabled because it isn't provisioned, because the instance is in onboard-only mode, or because scanning is disabled for the module in the instance `scan_config`.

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
              "$ref": "#/components/schemas/GetInstanceRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetInstanceDetailsResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Cloud instance management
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

## Get all or filtered cloud instances

> Get the configuration details of all or filtered cloud instances. You can use a filter to exclude instances in a PENDING state.\
> \
> **Required license:** Cortex Cloud Posture Management

```yaml
paths:
  "/public_api/v1/cloud_onboarding/get_instances":
    post:
      summary: Get all or filtered cloud instances
      operationId: postGetInstances
      description: |-
        Get the configuration details of all or filtered cloud instances. You can use a filter to exclude instances in a PENDING state.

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
              "$ref": "#/components/schemas/ListInstancesRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetInstancesResponse"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Cloud instance management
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
    GetInstancesResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/InstanceListItem"
            FILTER_COUNT:
              type: integer
            TOTAL_COUNT:
              type: integer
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
          description: The display name of the primary account associated with this cloud instance. For organization and organizational unit scopes, this field may be empty if no account name association is found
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

## Edit a cloud instance

> Edit the configuration settings of the specified cloud instance. After editing, there is a notice in the UI that there are pending changes. The changes are applied after you execute the template in the CSP after editing. \
> \
> **IBM Cloud API key rotation:** To issue a new API key for an IBM Cloud instance, set `edit_api_key` to `true`. Deploy the updated Terraform template, then provide the new `api_key` output with `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields` and `POST /public_api/v1/cloud_onboarding/edit_custom_connector`.\
> \
> **Onboard-only mode:** To start environment scanning on an instance that was created with `scope_modifications.onboard_only_mode` set to `true`, set `onboard_only_mode` to `false`. You can't switch back to onboard-only mode afterward. To keep the instance in onboard-only mode, include `"onboard_only_mode": true` in every edit.\
> \
> **Required license:** Cortex Cloud Posture Management

