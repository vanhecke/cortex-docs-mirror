# Asset Groups

Path: Cortex XSIAM APIs > Cortex Platform > Asset Groups
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/asset-groups
Part: 3 of 3
## Update an Asset Group

> Update the Asset Group specified by Asset Group ID.\
> \
> The request replaces the Asset Group definition. `group_name`, `group_type`, and `membership_predicate` are required. The group name must be unique.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/asset-groups/update/{group_id}":
    post:
      tags:
      - Asset groups
      operationId: post-public_api-v1-asset-groups-update-by-id
      parameters:
      - name: group_id
        in: path
        description: Asset Group ID
        required: true
        schema:
          type: string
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
      requestBody:
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/update_group_id_body"
        required: true
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericAssetGroupsResponse"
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
        Update the Asset Group specified by Asset Group ID.

        The request replaces the Asset Group definition. `group_name`, `group_type`, and `membership_predicate` are required. The group name must be unique.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      summary: Update an Asset Group
components:
  schemas:
    update_group_id_body:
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
    GenericAssetGroupsResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply"
    GenericAssetGroupsResponse_reply:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply_data"
    GenericAssetGroupsResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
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

## Delete an Asset Group

> Delete the Asset Group specified by Asset Group ID.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/asset-groups/delete/{group_id}":
    post:
      tags:
      - Asset groups
      operationId: post-public_api-v1-asset-groups-delete-by-id
      parameters:
      - name: group_id
        in: path
        description: Asset Group ID
        required: true
        schema:
          type: string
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
                "$ref": "#/components/schemas/GenericAssetGroupsResponse"
        '403':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/UnauthorizedErrorResponse"
        '409':
          description: Conflict. The Asset Group could not be deleted.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ConflictErrorResponse"
        '500':
          description: Internal Server Error, Invalid Input
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenericErrorResponse"
      description: |-
        Delete the Asset Group specified by Asset Group ID.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      summary: Delete an Asset Group
components:
  schemas:
    GenericAssetGroupsResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply"
    GenericAssetGroupsResponse_reply:
      type: object
      properties:
        data:
          "$ref": "#/components/schemas/GenericAssetGroupsResponse_reply_data"
    GenericAssetGroupsResponse_reply_data:
      type: object
      properties:
        success:
          type: boolean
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
