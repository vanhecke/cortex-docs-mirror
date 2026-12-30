# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 8 of 17
## The FilterData object

```yaml
components:
  schemas:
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

## The SortCriteria object

```yaml
components:
  schemas:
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
```

## The Paging object

```yaml
components:
  schemas:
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
```

## The AndPredicate object

```yaml
components:
  schemas:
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
```

## The FilterCriteria object

```yaml
components:
  schemas:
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
```

## The OrPredicate object

```yaml
components:
  schemas:
    OrPredicate:
      type: object
      properties:
        OR:
          type: array
          description: A list of filter criteria to be combined with OR logic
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
```

## The GetInstancesResponse object

```yaml
components:
  schemas:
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

## The GetAccountsRequestData object

```yaml
components:
  schemas:
    GetAccountsRequestData:
      type: object
      properties:
        request_data:
          type: object
          required:
          - instance_id
          description: |-
            Valid values for the filter field `SEARCH_FIELD` include:

            - `STATUS`
            - `ACCOUNT_NAME`
            - `CLOUD_ACCOUNT_ID`
            - `ENVIRONMENT`
            - `TYPE`
            - `CREATED_AT`
          properties:
            instance_id:
              type: string
              description: The ID of the cloud instance for which to list accounts. To obtain instance IDs, use [Get all or filtered cloud instances](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cloud-onboarding/cloud-instance-management#post-public_api-v1-cloud_onboarding-get_instances).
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

## The GetAccountsResponse object

```yaml
components:
  schemas:
    GetAccountsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/AccountItem"
            FILTER_COUNT:
              type: integer
            TOTAL_COUNT:
              type: integer
    AccountItem:
      type: object
      description: A single cloud account in the list response.
      properties:
        account_name:
          type: string
        cloud_account_id:
          type: string
          description: The cloud service provider account identifier
        account_type:
          type: string
          description: Type of the account
          enum:
          - ACCOUNT
          - ORGANIZATION
          - MANAGEMENT_GROUP
          - TENANT
          - WORKSPACE_DOMAIN
          - PROJECT
          - ORGANIZATIONAL_UNIT
        status:
          type: string
          enum:
          - ENABLED
          - DISABLED
          - DELETED
        environment:
          type: string
          enum:
          - NONE
          - DEVELOPMENT
          - STAGING
          - TESTING
          - PRODUCTION
        created_at:
          type: integer
          format: int64
          description: Account creation timestamp
```

## The BaseError object

```yaml
components:
  schemas:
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
```

## The EditOutpostResponse object

```yaml
components:
  schemas:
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
```

## The CreateInstanceRequestData object

