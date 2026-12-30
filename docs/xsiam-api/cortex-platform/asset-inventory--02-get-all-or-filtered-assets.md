# Asset Inventory

Path: Cortex XSIAM APIs > Cortex Platform > Asset Inventory
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-inventory
Part: 2 of 3
## Get all or filtered assets

> Retrieve detailed information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces.\
> \
> Use `filters` to narrow the results. A filter is an `AND` or `OR` object that contains filter conditions (`SEARCH_FIELD`, `SEARCH_TYPE`, `SEARCH_VALUE`) and nested `AND`/`OR` groups, to any depth.\
> \
> - You can filter and sort only on fields marked as filterable or sortable by `GET /public_api/v1/assets/schema`.\
> - For ENUM fields, get the valid values from `GET /public_api/v1/assets/enum/{field_name}`.\
> - Each request returns up to 1,000 assets. `search_to` minus `search_from` cannot exceed 1,000.\
> \
> To find assets by owner, filter on `xdm.asset.owners` with the `ARRAY_CONTAINS` operator, or with `ARRAY_NOT_CONTAINS` to exclude an owner. The `xdm.asset.owners` field is not sortable, and `xdm.asset.owners_obj` can be neither filtered nor sorted.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/assets":
    post:
      tags:
      - Asset inventory
      summary: Get all or filtered assets
      operationId: fetch_all_assets
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/assets_body"
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: array
                        items:
                          type: object
                          properties:
                            issues_breakdown:
                              type: object
                              properties:
                                critical:
                                  type: integer
                                  description: Number of critical issues
                                high:
                                  type: integer
                                  description: Number of high issues
                                low:
                                  type: integer
                                  description: Number of low issues
                                medium:
                                  type: integer
                                  description: Number of medium issues
                            xdm.asset.first_observed:
                              type: integer
                              description: Timestamp of when the asset was first observed
                            xdm.asset.cloud.region:
                              description: Region of the cloud asset
                              type: string
                              nullable: true
                            xdm.asset.last_observed:
                              type: integer
                              description: Timestamp of when the asset was last observed
                            issues_critical:
                              type: integer
                            xdm.asset.strong_id:
                              type: string
                            xdm.asset.type.category:
                              type: string
                              description: A more detailed grouping within a class. It categorizes assets based on their normalized function or common type, regardless of the provider or implementation.
                            xdm.asset.name:
                              type: string
                              description: Asset name
                              nullable: true
                            xdm.asset.type.name:
                              type: string
                              description: Represents the provider-specific name for a particular asset within a category.
                            cases_breakdown:
                              type: object
                              properties:
                                critical:
                                  type: integer
                                  description: Number of critical cases
                                high:
                                  type: integer
                                  description: Number of high cases
                                low:
                                  type: integer
                                  description: Number of low cases
                                medium:
                                  type: integer
                                  description: Number of medium cases
                            xdm.asset.provider:
                              type: string
                            xdm.asset.type.class:
                              type: string
                              description: The highest-level grouping of assets based on their general purpose or domain. It is a broad classification that defines the overall function of the assets
                            xdm.asset.id:
                              type: string
                              description: Asset ID
                            xdm.asset.type.id:
                              type: string
                              description: Asset type ID
                            cases_critical:
                              type: integer
                            xdm.asset.group_ids:
                              type: array
                              description: List of asset group IDs
                              items:
                                type: string
                            xdm.asset.realm:
                              type: string
                            xdm.asset.hierarchy.path:
                              type: string
                              description: The asset's hierarchy path as a delimited name, for example "Acme Corp/Engineering". Hierarchies may be partial depending on account permissions.
                              nullable: true
                            xdm.asset.hierarchy.id_path:
                              type: string
                              description: The leaf identifier of the asset's hierarchy, for example "5590382716". Hierarchies may be partial depending on account permissions.
                              nullable: true
                            xdm.asset.resource_group:
                              type: string
                              description: The resource group the asset belongs to.
                              nullable: true
                            xdm.asset.owners:
                              type: array
                              description: Names of the owners of the asset, for example email addresses or person names. Owners are collected from all sources that report the asset, and duplicates are removed. Filterable. Not sortable.
                              items:
                                type: string
                              nullable: true
                            xdm.asset.owners_obj:
                              type: array
                              description: The owners of the asset with their derivation details. Each object has the owner `name` and the `type` that describes how the owner was derived, for example `tag` (from a cloud tag) or `cmdb` (from a CMDB record). The same person can appear in more than one object, so this array can be longer than `xdm.asset.owners`. Returned for display and provenance. You cannot filter or sort by this field.
                              items:
                                type: object
                                properties:
                                  name:
                                    type: string
                                    description: The owner name.
                                  type:
                                    type: string
                                    description: How the owner was derived, for example `tag` or `cmdb`.
                              nullable: true
                            xdm.host.ipv4_addresses:
                              type: array
                              items:
                                type: string
                      metadata:
                        type: object
                        properties:
                          filter_count:
                            type: integer
                            description: Number of assets returned
                          total_count:
                            type: integer
                            description: Number of total results of this filter without paging
        '400':
          description: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a requested range larger than 1,000 results.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BadRequestErrorResponse"
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '500':
          description: Internal Server Error. Also returned when a required parameter is missing.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Retrieve detailed information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces.

        Use `filters` to narrow the results. A filter is an `AND` or `OR` object that contains filter conditions (`SEARCH_FIELD`, `SEARCH_TYPE`, `SEARCH_VALUE`) and nested `AND`/`OR` groups, to any depth.

        - You can filter and sort only on fields marked as filterable or sortable by `GET /public_api/v1/assets/schema`.
        - For ENUM fields, get the valid values from `GET /public_api/v1/assets/enum/{field_name}`.
        - Each request returns up to 1,000 assets. `search_to` minus `search_from` cannot exceed 1,000.

        To find assets by owner, filter on `xdm.asset.owners` with the `ARRAY_CONTAINS` operator, or with `ARRAY_NOT_CONTAINS` to exclude an owner. The `xdm.asset.owners` field is not sortable, and `xdm.asset.owners_obj` can be neither filtered nor sorted.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
components:
  schemas:
    assets_body:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              anyOf:
              - "$ref": "#/components/schemas/AndFilter"
              - "$ref": "#/components/schemas/OrFilter"
              description: Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
            on_demand_fields:
              type: array
              items:
                type: string
              description: A list of additional fields to return. Must be a list. If omitted, the normalized asset fields are returned. If you send a list, include `xdm.asset.owners` to get the owners.
            sort:
              "$ref": "#/components/schemas/Sort"
            search_from:
              type: integer
              description: 'An integer representing the starting offset within the query result set from which you want assets returned. Default: `0`.'
            search_to:
              type: integer
              description: An integer representing the end offset within the result set after which you do not want assets returned. <br />Assets in the asset inventory that are indexed higher than this value are not returned in the final results set. <br />`search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    AndFilter:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/AndFilter"
            - "$ref": "#/components/schemas/OrFilter"
    FilterCondition:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          - IS
          - IS_NOT
          - LIKE_ANY
          - NOT_LIKE_ANY
          - JSON_SEARCH
          - CONTAINS_IN_LIST
          - NOT_CONTAINS_IN_LIST
          - ARRAY_LEN_EQ
          - ARRAY_LEN_NEQ
          - ARRAY_CONTAINS_NUMBERS
          - JSON_EQ
          - JSON_NEQ
          - JSON_WILDCARD
          - JSON_WILDCARD_NOT
          - JSON_GT
          - JSON_LT
          - JSON_GTE
          - JSON_LTE
          - JSON_CONTAINS
          - JSON_CONTAINS_NOT
          - JSON_ARRAY_CONTAINS
          - JSON_ARRAY_CONTAINS_NOT
          - JSON_ARRAY_NOT_CONTAINED_IN
          - JSON_IS_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: |-
            The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`.

            `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`.

            For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    OrFilter:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/AndFilter"
            - "$ref": "#/components/schemas/OrFilter"
    Sort:
      type: array
      items:
        "$ref": "#/components/schemas/SortObject"
    SortObject:
      required:
      - FIELD
      type: object
      properties:
        FIELD:
          type: string
          description: The field according to which you want the results to be sorted. Must be a sortable field.
        ORDER:
          type: string
          enum:
          - DESC
          - ASC
          description: |-
            Sort order. Valid values include:
            - `ASC` (ascending order)
            - `DESC` (descending order)

            Default: `DESC`.
    BadRequestErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    UnauthorizedErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
    GenericErrorResponse:
      type: object
      properties:
        err_code:
          type: integer
        err_msg:
          type: string
        err_extra:
          type: string
```

