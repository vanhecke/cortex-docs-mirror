# Asset Inventory
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/asset-inventory, xdr-api/cortex-platform/asset-inventory, cortex-cloud-api/cortex-platform/asset-inventory

APIs for managing assets in the asset inventory

## Get all or filtered assets

[only XSIAM]

> Retrieve detailed information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces.\
> \
> Use \`filters\` to narrow the results. A filter is an \`AND\` or \`OR\` object that contains filter conditions (\`SEARCH\_FIELD\`, \`SEARCH\_TYPE\`, \`SEARCH\_VALUE\`) and nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \- You can filter and sort only on fields marked as filterable or sortable by \`GET /public\_api/v1/assets/schema\`.\
> \- For ENUM fields, get the valid values from \`GET /public\_api/v1/assets/enum/{field\_name}\`.\
> \- Each request returns up to 1,000 assets. \`search\_to\` minus \`search\_from\` cannot exceed 1,000.\
> \
> To find assets by owner, filter on \`xdm.asset.owners\` with the \`ARRAY\_CONTAINS\` operator, or with \`ARRAY\_NOT\_CONTAINS\` to exclude an owner. The \`xdm.asset.owners\` field is not sortable, and \`xdm.asset.owners\_obj\` can be neither filtered nor sorted.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieve detailed information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces.\
> \
> Use \`filters\` to narrow the results. A filter is an \`AND\` or \`OR\` object that contains filter conditions (\`SEARCH\_FIELD\`, \`SEARCH\_TYPE\`, \`SEARCH\_VALUE\`) and nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \- You can filter and sort only on fields marked as filterable or sortable by \`GET /public\_api/v1/assets/schema\`.\
> \- For ENUM fields, get the valid values from \`GET /public\_api/v1/assets/enum/{field\_name}\`.\
> \- Each request returns up to 1,000 assets. \`search\_to\` minus \`search\_from\` cannot exceed 1,000.\
> \
> To find assets by owner, filter on \`xdm.asset.owners\` with the \`ARRAY\_CONTAINS\` operator, or with \`ARRAY\_NOT\_CONTAINS\` to exclude an owner. The \`xdm.asset.owners\` field is not sortable, and \`xdm.asset.owners\_obj\` can be neither filtered nor sorted.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve detailed information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces.\
> \
> Use \`filters\` to narrow the results. A filter is an \`AND\` or \`OR\` object that contains filter conditions (\`SEARCH\_FIELD\`, \`SEARCH\_TYPE\`, \`SEARCH\_VALUE\`) and nested \`AND\`/\`OR\` groups, to any depth.\
> \
> \- You can filter and sort only on fields marked as filterable or sortable by \`GET /public\_api/v1/assets/schema\`.\
> \- For ENUM fields, get the valid values from \`GET /public\_api/v1/assets/enum/{field\_name}\`.\
> \- Each request returns up to 1,000 assets. \`search\_to\` minus \`search\_from\` cannot exceed 1,000.\
> \
> To find assets by owner, filter on \`xdm.asset.owners\` with the \`ARRAY\_CONTAINS\` operator, or with \`ARRAY\_NOT\_CONTAINS\` to exclude an owner. The \`xdm.asset.owners\` field is not sortable, and \`xdm.asset.owners\_obj\` can be neither filtered nor sorted.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset inventory`

**POST** `/public_api/v1/assets` (fetch_all_assets)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `assets_body`
Responses:
- 200: Ok
  - `reply` (object)
    - `data` (array of object)
      - `cases_breakdown` (object)
        - `critical` (integer): Number of critical cases
        - `high` (integer): Number of high cases
        - `low` (integer): Number of low cases
        - `medium` (integer): Number of medium cases
      - `cases_critical` (integer)
      - `issues_breakdown` (object)
        - `critical` (integer): Number of critical issues
        - `high` (integer): Number of high issues
        - `low` (integer): Number of low issues
        - `medium` (integer): Number of medium issues
      - `issues_critical` (integer)
      - `xdm.asset.cloud.region` (string): Region of the cloud asset
      - `xdm.asset.first_observed` (integer): Timestamp of when the asset was first observed
      - `xdm.asset.group_ids` (array of string): List of asset group IDs
      - `xdm.asset.hierarchy.id_path` (string): The leaf identifier of the asset's hierarchy, for example "5590382716". Hierarchies may be partial depending on account permissions.
      - `xdm.asset.hierarchy.path` (string): The asset's hierarchy path as a delimited name, for example "Acme Corp/Engineering". Hierarchies may be partial depending on account permissions.
      - `xdm.asset.id` (string): Asset ID
      - `xdm.asset.last_observed` (integer): Timestamp of when the asset was last observed
      - `xdm.asset.name` (string): Asset name
      - `xdm.asset.owners` (array of string): Names of the owners of the asset, for example email addresses or person names. Owners are collected from all sources that report the asset, and duplicates are removed. Filterable. Not sortable.
      - `xdm.asset.owners_obj` (array of object): The owners of the asset with their derivation details. Each object has the owner `name` and the `type` that describes how the owner was derived, for example `tag` (from a cloud tag) or `cmdb` (from a CMDB record). The same person can appear in more than one object, so this array can be longer than `xdm.asset.owners`. Returned for display and provenance. You cannot filter or sort by this field.
        - `name` (string): The owner name.
        - `type` (string): How the owner was derived, for example `tag` or `cmdb`.
      - `xdm.asset.provider` (string)
      - `xdm.asset.realm` (string)
      - `xdm.asset.resource_group` (string): The resource group the asset belongs to.
      - `xdm.asset.strong_id` (string)
      - `xdm.asset.type.category` (string): A more detailed grouping within a class. It categorizes assets based on their normalized function or common type, regardless of the provider or implementation.
      - `xdm.asset.type.class` (string): The highest-level grouping of assets based on their general purpose or domain. It is a broad classification that defines the overall function of the assets
      - `xdm.asset.type.id` (string): Asset type ID
      - `xdm.asset.type.name` (string): Represents the provider-specific name for a particular asset within a category.
      - `xdm.host.ipv4_addresses` (array of string)
    - `metadata` (object)
      - `filter_count` (integer): Number of assets returned
      - `total_count` (integer): Number of total results of this filter without paging
- 400: Bad Request. Invalid input, for example an unknown or non-filterable field, an unsupported operator or ENUM value, or a requested range larger than 1,000 results.
  - `BadRequestErrorResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 500: Internal Server Error. Also returned when a required parameter is missing.
  - `GenericErrorResponse`

Schemas:
- `assets_body` (object)
  - `request_data` (object)
    - `filters` (): Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
      - anyOf:
        - `AndFilter`
        - `OrFilter`
      - (): Filter the assets. Use an `AND` or `OR` object. Groups can be nested to any depth.
    - `on_demand_fields` (array of string): A list of additional fields to return. Must be a list. If omitted, the normalized asset fields are returned. If you send a list, include `xdm.asset.owners` to get the owners.
    - `search_from` (integer): An integer representing the starting offset within the query result set from which you want assets returned. Default: `0`.
    - `search_to` (integer): An integer representing the end offset within the result set after which you do not want assets returned. <br />Assets in the asset inventory that are indexed higher than this value are not returned in the final results set. <br />`search_to` minus `search_from` cannot exceed 1,000. If omitted, defaults to `search_from` + 1,000.
    - `sort` (`Sort`)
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
- `AndFilter` (object)
  - `AND` (array of , required): A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
    - anyOf:
      - `FilterCondition`
      - `AndFilter`
      - `OrFilter`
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
- `Sort` (array of `SortObject`)
  - (array of `SortObject`)
- `SortObject` (object)
  - `FIELD` (string, required): The field according to which you want the results to be sorted. Must be a sortable field.
  - `ORDER` (string, enum: DESC, ASC): Sort order. Valid values include: - `ASC` (ascending order) - `DESC` (descending order) Default: `DESC`.

## Get asset by ID

[only XSIAM]

> Retrieve detailed information about the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieve detailed information about the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Retrieve detailed information about the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset inventory`

**GET** `/public_api/v1/assets/{id}` (get-public_api-v1-assets-by-id)
Path parameters: `id` (string, required): Asset ID
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `data` (array of object)
    - `cases_breakdown` (object)
      - `critical` (integer): Number of critical cases
      - `high` (integer): Number of high cases
      - `low` (integer): Number of low cases
      - `medium` (integer): Number of medium cases
    - `cases_critical` (integer)
    - `issues_breakdown` (object)
      - `critical` (integer): Number of critical issues
      - `high` (integer): Number of high issues
      - `low` (integer): Number of low issues
      - `medium` (integer): Number of medium issues
    - `issues_critical` (integer)
    - `xdm.asset.cloud.region` (string): Region of the cloud asset
    - `xdm.asset.first_observed` (integer): Timestamp of when the asset was first observed
    - `xdm.asset.group_ids` (array of string): List of asset group IDs
    - `xdm.asset.id` (string): Asset ID
    - `xdm.asset.last_observed` (integer): Timestamp of when the asset was last observed
    - `xdm.asset.name` (string): Asset name
    - `xdm.asset.owners` (array of string): Names of the owners of the asset, for example email addresses or person names. Owners are collected from all sources that report the asset, and duplicates are removed. Can be used as a filter field in POST /public_api/v1/assets.
    - `xdm.asset.owners_obj` (array of object): The owners of the asset with their derivation details. Each object has the owner `name` and the `type` that describes how the owner was derived, for example `tag` (from a cloud tag) or `cmdb` (from a CMDB record). The same person can appear in more than one object, so this array can be longer than `xdm.asset.owners`. Returned for display and provenance. You cannot filter or sort by this field.
      - `name` (string): The owner name.
      - `type` (string): How the owner was derived, for example `tag` or `cmdb`.
    - `xdm.asset.provider` (string)
    - `xdm.asset.realm` (string)
    - `xdm.asset.strong_id` (string)
    - `xdm.asset.type.category` (string): A more detailed grouping within a class. It categorizes assets based on their normalized function or common type, regardless of the provider or implementation.
    - `xdm.asset.type.class` (string): The highest-level grouping of assets based on their general purpose or domain. It is a broad classification that defines the overall function of the assets.
    - `xdm.asset.type.id` (string): Asset type ID
    - `xdm.asset.type.name` (string): Represents the provider-specific name for a particular asset within a category
    - `xdm.host.ipv4_addresses` (array of string)
  - `metadata` (object)
    - `filter_count` (integer)
    - `total_count` (integer)
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 404: Asset Not Found
  - `NotFoundErrorResponse`
- 500: Internal Server Error
  - `GenericErrorResponse`

Schemas:
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `NotFoundErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## Get raw fields of asset by ID

[only XSIAM]

> Get the raw fields of the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the raw fields of the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get the raw fields of the asset specified by asset ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset inventory`

**GET** `/public_api/v1/assets/{id}/raw_fields` (get-public_api-v1-assets-raw-fields-by-id)
Path parameters: `id` (string, required): Asset ID
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `reply` (object)
    - `data` (array of object)
      - `xdm__asset__raw_fields` (object)
        - `Platform Discovery` (object)
          - `Adjustable` (boolean)
          - `Description` (string)
          - `GlobalQuota` (boolean)
          - `QuotaAppliedAtLevel` (string)
          - `QuotaArn` (string)
          - `QuotaCode` (string)
          - `QuotaName` (string)
          - `ServiceCode` (string)
          - `ServiceName` (string)
          - `Unit` (string)
          - `Value` (integer)
    - `metadata` (object)
      - `filter_count` (integer)
      - `total_count` (integer)
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 404: Asset Not Found
  - `NotFoundErrorResponse`
- 500: Internal Server Error
  - `GenericErrorResponse`

Schemas:
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `NotFoundErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)

## Get schema of asset inventory

[only XSIAM]

> Get the schema of the asset inventory, including the field names, pretty field names, and field type for every entry in the data model.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the schema of the asset inventory, including the field names, pretty field names, and field type for every entry in the data model.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get the schema of the asset inventory, including the field names, pretty field names, and field type for every entry in the data model.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset inventory`

**GET** `/public_api/v1/assets/schema` (get-public_api-v1-assets-get-schema)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `GetSchemaResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 500: Internal Server Error
  - `GenericErrorResponse`

Schemas:
- `GetSchemaResponse` (object)
  - `reply` (`GetSchemaResponse_reply`)
- `UnauthorizedErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GenericErrorResponse` (object)
  - `err_code` (integer)
  - `err_extra` (string)
  - `err_msg` (string)
- `GetSchemaResponse_reply` (object)
  - `data` (array of `SchemaField`)
- `SchemaField` (object)
  - `data_type` (string, enum: TEXT, ENUM, INT, JSON, BOOLEAN, TIMESTAMP, FLOAT): Data type
  - `field_name` (string): Data model field name
  - `field_pretty_name` (string): Data model pretty field name

## Get enum values of specified field

[only XSIAM]

> \*\*Required license:\*\* Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

[/only]

[only XDR]

> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Asset inventory`

**GET** `/public_api/v1/assets/enum/{field_name}` (get-public_api-v1-assets-get-enum-by-field-name)
Path parameters: `field_name` (string, required): Field name - must be of type Enum
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `EnumValuesResponse`
- 400: Bad Request. The field does not exist or is not of type ENUM.
  - `BadRequestErrorResponse`
- 403: Unauthorized
  - `UnauthorizedErrorResponse`
- 500: Internal Server Error
  - `GenericErrorResponse`

Schemas:
- `EnumValuesResponse` (object)
  - `reply` (`EnumValuesResponse_reply`)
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
- `EnumField` (object)
  - `NAME` (string)
  - `PRETTY_NAME` (string)
- `EnumValuesResponse_reply` (object)
  - `data` (array of `EnumField`)
