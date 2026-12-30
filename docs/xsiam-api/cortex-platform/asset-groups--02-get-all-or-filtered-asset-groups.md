# Asset Groups

Path: Cortex XSIAM APIs > Cortex Platform > Asset Groups
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups
Part: 2 of 3
## Get all or filtered asset groups

> By grouping assets based on shared attributes, you can address them collectively. Asset groups enable more efficient bulk actions and simplifies both filtering and scoping within the inventory and across the platform.\
> \
> Get all or filtered asset groups.\
> \
> Filters can contain nested `AND`/`OR` groups, to any depth. Each request returns up to 1,000 Asset Groups.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/asset-groups":
    post:
      tags:
      - Asset groups
      operationId: post-public_api-v1-asset-groups-get
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/assetgroups_body"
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
                "$ref": "#/components/schemas/GenericApiResponse"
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
        By grouping assets based on shared attributes, you can address them collectively. Asset groups enable more efficient bulk actions and simplifies both filtering and scoping within the inventory and across the platform.

        Get all or filtered asset groups.

        Filters can contain nested `AND`/`OR` groups, to any depth. Each request returns up to 1,000 Asset Groups.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      summary: Get all or filtered asset groups
components:
  schemas:
    assetgroups_body:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              oneOf:
              - "$ref": "#/components/schemas/AndFilterForGroups"
              - "$ref": "#/components/schemas/OrFilterForGroups"
              description: Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
            sort:
              "$ref": "#/components/schemas/SortForGroups"
            search_from:
              type: integer
              description: 'The starting offset within the result set. Default: `0`.'
            search_to:
              type: integer
              description: The end offset within the result set. `search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    AndFilterForGroups:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    FilterConditionForGroups:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The Asset Group field you want to filter. Field names are case-insensitive.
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
          description: The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    OrFilterForGroups:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    SortForGroups:
      type: array
      items:
        "$ref": "#/components/schemas/SortObjectForGroups"
    SortObjectForGroups:
      required:
      - FIELD
      type: object
      properties:
        FIELD:
          type: string
        ORDER:
          type: string
          enum:
          - DESC
          - ASC
          description: 'Sort order. Default: `DESC`.'
    GenericApiResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GenericApiResponse_reply"
    GenericApiResponse_reply:
      type: object
      properties:
        data:
          type: array
          items:
            type: object
        metadata:
          "$ref": "#/components/schemas/GenericApiResponse_reply_metadata"
    GenericApiResponse_reply_metadata:
      type: object
      properties:
        filter_count:
          type: integer
        total_count:
          type: integer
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

## Create an Asset Group

> Create a dynamic or static Asset Group.\
> \
> - **Dynamic:** Define the filter conditions in `membership_predicate`. Any asset that meets the conditions is included in the group.\
> - **Static:** Specify the individual assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.\
> \
> `group_name`, `group_type`, and `membership_predicate` are required. The group name must be unique. `membership_predicate` can contain nested `AND`/`OR` groups, to any depth.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/asset-groups/create":
    post:
      tags:
      - Asset groups
      operationId: post-public_api-v1-asset-groups-create
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/assetgroups_create_body"
        required: true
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
                "$ref": "#/components/schemas/CreateAssetGroupResponse"
        '400':
          description: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a group name that already exists.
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
        '409':
          description: Conflict. The Asset Group could not be saved, for example because the filter is invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ConflictErrorResponse"
        '500':
          description: Internal Server Error. Also returned when a required parameter is missing.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Create a dynamic or static Asset Group.

        - **Dynamic:** Define the filter conditions in `membership_predicate`. Any asset that meets the conditions is included in the group.
        - **Static:** Specify the individual assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.

        `group_name`, `group_type`, and `membership_predicate` are required. The group name must be unique. `membership_predicate` can contain nested `AND`/`OR` groups, to any depth.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      summary: Create an Asset Group
components:
  schemas:
    assetgroups_create_body:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - asset_group
          properties:
            asset_group:
              "$ref": "#/components/schemas/AssetGroup"
    AssetGroup:
      type: object
      required:
      - group_name
      - group_type
      - membership_predicate
      properties:
        group_name:
          type: string
          description: Asset Group name. Must be unique.
        group_type:
          type: string
          enum:
          - Dynamic
          - Static
          description: |-
            The type of Asset Group. Valid values include:
            - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included.
            - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
        group_description:
          type: string
          description: 'Add an optional description to clarify the purpose of the Asset Group. Default: empty string.'
        membership_predicate:
          anyOf:
          - "$ref": "#/components/schemas/AndFilter"
          - "$ref": "#/components/schemas/OrFilter"
          description: Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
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
    CreateAssetGroupResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/CreateAssetGroupResponse_reply"
    CreateAssetGroupResponse_reply:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/CreateAssetGroupResponse_reply_data"
    CreateAssetGroupResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
          description: Whether the Asset Group creation was successful
        asset_group_id:
          type: integer
          description: ID of the new Asset Group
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
    ConflictErrorResponse:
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

