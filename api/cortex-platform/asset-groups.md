# Asset Groups
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/asset-groups, xdr-api/cortex-platform/asset-groups, cortex-cloud-api/cortex-platform/asset-groups

APIs for managing asset groups

## Get all or filtered asset groups

[only XSIAM]

> By grouping assets based on shared attributes, you can address them collectively. Asset groups enable more efficient bulk actions and simplifies both filtering and scoping within the inventory and across the platform.\
> \
> Get all or filtered asset groups.\
> \
> Filters can contain nested \`AND\`/\`OR\` groups, to any depth. Each request returns up to 1,000 Asset Groups.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> By grouping assets based on shared attributes, you can address them collectively. Asset groups enable more efficient bulk actions and simplifies both filtering and scoping within the inventory and across the platform.\
> \
> Get all or filtered asset groups.\
> \
> Filters can contain nested \`AND\`/\`OR\` groups, to any depth. Each request returns up to 1,000 Asset Groups.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> By grouping assets based on shared attributes, you can address them collectively. Asset groups enable more efficient bulk actions and simplifies both filtering and scoping within the inventory and across the platform.\
> \
> Get all or filtered asset groups.\
> \
> Filters can contain nested \`AND\`/\`OR\` groups, to any depth. Each request returns up to 1,000 Asset Groups.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset groups`

**POST** `/public_api/v1/asset-groups` (post-public_api-v1-asset-groups-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `assetgroups_body`
Responses:
- 200: Ok
  - `GenericApiResponse`
- 400: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a requested range larger than 1,000 results.
  - `BadRequestErrorResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 500: Internal Server Error. Also returned when a required parameter is missing.
  - `GenericErrorResponse`

Schemas:
- `assetgroups_body` (object)
  - `request_data` (object)
    - `filters` (): Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
      - oneOf:
        - `AndFilterForGroups`
        - `OrFilterForGroups`
      - (): Filter the Asset Groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - `search_from` (integer): The starting offset within the result set. Default: `0`.
    - `search_to` (integer): The end offset within the result set. `search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    - `sort` (`SortForGroups`)
- `GenericApiResponse` (object)
  - `reply` (`GenericApiResponse_reply`)
- `BadRequestErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `AndFilterForGroups` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `FilterConditionForGroups` (object)
  - `SEARCH_FIELD` (string, required): The Asset Group field you want to filter. Field names are case-insensitive.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
- `GenericApiResponse_reply` (object)
  - `data` (array of object)
  - `metadata` (`GenericApiResponse_reply_metadata`)
- `GenericApiResponse_reply_metadata` (object)
  - `filter_count` (integer)
  - `total_count` (integer)
- `OrFilterForGroups` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterConditionForGroups`
      - `AndFilterForGroups`
      - `OrFilterForGroups`
- `SortForGroups` (array of `SortObjectForGroups`)
  - (array of `SortObjectForGroups`)
- `SortObjectForGroups` (object)
  - `FIELD` (string, required)
  - `ORDER` (string, enum: DESC, ASC): Sort order. Default: `DESC`.

## Create an Asset Group

[only XSIAM]

> Create a dynamic or static Asset Group.\
> \
> \- \*\*Dynamic:\*\* Define the filter conditions in \`membership\_predicate\`. Any asset that meets the conditions is included in the group.\
> \- \*\*Static:\*\* Specify the individual assets in \`membership\_predicate\`, for example by filtering on \`xdm.asset.id\`.\
> \
> \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique. \`membership\_predicate\` can contain nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Create a dynamic or static Asset Group.\
> \
> \- \*\*Dynamic:\*\* Define the filter conditions in \`membership\_predicate\`. Any asset that meets the conditions is included in the group.\
> \- \*\*Static:\*\* Specify the individual assets in \`membership\_predicate\`, for example by filtering on \`xdm.asset.id\`.\
> \
> \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique. \`membership\_predicate\` can contain nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Create a dynamic or static Asset Group.\
> \
> \- \*\*Dynamic:\*\* Define the filter conditions in \`membership\_predicate\`. Any asset that meets the conditions is included in the group.\
> \- \*\*Static:\*\* Specify the individual assets in \`membership\_predicate\`, for example by filtering on \`xdm.asset.id\`.\
> \
> \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique. \`membership\_predicate\` can contain nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset groups`

**POST** `/public_api/v1/asset-groups/create` (post-public_api-v1-asset-groups-create)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `assetgroups_create_body`
Responses:
- 200: Ok
  - `CreateAssetGroupResponse`
- 400: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a group name that already exists.
  - `BadRequestErrorResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 409: Conflict. The Asset Group could not be saved, for example because the filter is invalid.
  - `ConflictErrorResponse`
- 500: Internal Server Error. Also returned when a required parameter is missing.
  - `GenericErrorResponse`

Schemas:
- `assetgroups_create_body` (object)
  - `request_data` (object, required)
    - `asset_group` (`AssetGroup`, required)
- `CreateAssetGroupResponse` (object)
  - `reply` (`CreateAssetGroupResponse_reply`)
- `BadRequestErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `ConflictErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `AssetGroup` (object)
  - `group_description` (string): Add an optional description to clarify the purpose of the Asset Group. Default: empty string.
  - `group_name` (string, required): Asset Group name. Must be unique.
  - `group_type` (string, required, enum: Dynamic, Static): The type of Asset Group. Valid values include: - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included. - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
  - `membership_predicate` (required): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - anyOf:
      - `AndFilter`
      - `OrFilter`
    - (): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
- `CreateAssetGroupResponse_reply` (object)
  - `data` (`CreateAssetGroupResponse_reply_data`)
- `CreateAssetGroupResponse_reply_data` (object)
  - `asset_group_id` (integer): ID of the new Asset Group
  - `success` (boolean): Whether the Asset Group creation was successful
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`

## Update an Asset Group

[only XSIAM]

> Update the Asset Group specified by Asset Group ID.\
> \
> The request replaces the Asset Group definition. \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update the Asset Group specified by Asset Group ID.\
> \
> The request replaces the Asset Group definition. \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Update the Asset Group specified by Asset Group ID.\
> \
> The request replaces the Asset Group definition. \`group\_name\`, \`group\_type\`, and \`membership\_predicate\` are required. The group name must be unique.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset groups`

**POST** `/public_api/v1/asset-groups/update/{group_id}` (post-public_api-v1-asset-groups-update-by-id)
Path parameters: `group_id` (string, required): Asset Group ID
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `update_group_id_body`
Responses:
- 200: Ok
  - `GenericAssetGroupsResponse`
- 400: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a group name that already exists.
  - `BadRequestErrorResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 409: Conflict. The Asset Group could not be saved, for example because the filter is invalid.
  - `ConflictErrorResponse`
- 500: Internal Server Error. Also returned when a required parameter is missing.
  - `GenericErrorResponse`

Schemas:
- `update_group_id_body` (object)
  - `request_data` (object, required)
    - `asset_group` (`AssetGroup`, required)
- `GenericAssetGroupsResponse` (object)
  - `reply` (`GenericAssetGroupsResponse_reply`)
- `BadRequestErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `ConflictErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
- `AssetGroup` (object)
  - `group_description` (string): Add an optional description to clarify the purpose of the Asset Group. Default: empty string.
  - `group_name` (string, required): Asset Group name. Must be unique.
  - `group_type` (string, required, enum: Dynamic, Static): The type of Asset Group. Valid values include: - `Dynamic`: Assets grouped using filters. Any asset that meets the defined criteria is included. - `Static`: Manually add individual assets to be included in a group. Specify the assets in `membership_predicate`, for example by filtering on `xdm.asset.id`.
  - `membership_predicate` (required): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - anyOf:
      - `AndFilter`
      - `OrFilter`
    - (): Define the filter conditions for selecting which assets are included in the Asset Group. Required for both dynamic and static groups. Use an `AND` or `OR` object. Groups can be nested to any depth.
- `FilterCondition` (object)
  - `SEARCH_FIELD` (string, required): The field you want to filter. Field names are case-insensitive. Only fields marked as filterable by `GET /public_api/v1/assets/schema` are supported. Any other field returns an error.
  - `SEARCH_TYPE` (string, required, enum: EQ, NEQ, GT, LT, GTE, LTE, IN, NIN, RLIKE, NRLIKE, WILDCARD, WILDCARD_NOT, CONTAINS, NCONTAINS, IP_MATCH, NIP_MATCH, ARRAY_CONTAINS, ARRAY_NOT_CONTAINS, IS_EMPTY, NIS_EMPTY, REGEX, REGEX_NOT, IPLIST_MATCH, NLISTIP_MATCH, INCIDR, NINCIDR, INCIDR6, NINCIDR6, RANGE, RELATIVE_TIMESTAMP, JSON_IS_NOT_EMPTY, IS, IS_NOT, LIKE_ANY, NOT_LIKE_ANY, JSON_SEARCH, CONTAINS_IN_LIST, NOT_CONTAINS_IN_LIST, ARRAY_LEN_EQ, ARRAY_LEN_NEQ, ARRAY_CONTAINS_NUMBERS, JSON_EQ, JSON_NEQ, JSON_WILDCARD, JSON_WILDCARD_NOT, JSON_GT, JSON_LT, JSON_GTE, JSON_LTE, JSON_CONTAINS, JSON_CONTAINS_NOT, JSON_ARRAY_CONTAINS, JSON_ARRAY_CONTAINS_NOT, JSON_ARRAY_NOT_CONTAINED_IN, JSON_IS_EMPTY): The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
  - `SEARCH_VALUE` (required): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
    - oneOf:
      - (string)
      - (boolean)
      - (integer)
      - (object)
    - (): The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. Can be a string, boolean, integer, or object. For example, to match a tag with `JSON_WILDCARD`, use `{"key": "owner", "value": "test"}`. `SEARCH_VALUE` is required in every condition, including for operators that ignore it, such as `IS_EMPTY` and `NIS_EMPTY`. For these operators, use any placeholder value, for example `"<No Value>"`. For ENUM fields, the value is case-insensitive and must be one of the values returned by `GET /public_api/v1/assets/enum/{field_name}`.
- `GenericAssetGroupsResponse_reply` (object)
  - `data` (`GenericAssetGroupsResponse_reply_data`)
- `GenericAssetGroupsResponse_reply_data` (object)
  - `success` (boolean)
- `OrFilter` (object)
  - `OR` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`

## Delete an Asset Group

[only XSIAM]

> Delete the Asset Group specified by Asset Group ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Delete the Asset Group specified by Asset Group ID.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Delete the Asset Group specified by Asset Group ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset groups`

**POST** `/public_api/v1/asset-groups/delete/{group_id}` (post-public_api-v1-asset-groups-delete-by-id)
Path parameters: `group_id` (string, required): Asset Group ID
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `GenericAssetGroupsResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 409: Conflict. The Asset Group could not be deleted.
  - `ConflictErrorResponse`
- 500: Internal Server Error, Invalid Input
  - `GenericErrorResponse`

Schemas:
- `GenericAssetGroupsResponse` (object)
  - `reply` (`GenericAssetGroupsResponse_reply`)
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `ConflictErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericAssetGroupsResponse_reply` (object)
  - `data` (`GenericAssetGroupsResponse_reply_data`)
- `GenericAssetGroupsResponse_reply_data` (object)
  - `success` (boolean)
