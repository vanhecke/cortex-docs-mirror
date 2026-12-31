# Widgets
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/widgets, xdr-api/cortex-platform/widgets, cortex-cloud-api/cortex-platform/widgets, agentix-api/cortex-agentix/widgets

APIs for managing widgets

## Get widgets

> Get widget details by filtering based on the widget title and widget creator.> \
>> \
> \*\*Note:\*\* The endpoint only returns custom XQL widgets. It doesn't return predefined widgets or widgets installed from content packs.> \
>> \
> Each request returns up to 100 widgets. Use \`search\_from\` and \`search\_to\` to page through the results.> \
>> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards or Dashboards & Reports > Reports

Server: `https://api-yourfqdn`

Tag `Widgets`

**POST** `/public_api/v1/widgets/get` (post-public_api-v1-widgets-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: title, created_by): Identifies the widget field the filter is matching. Filters are based on the following keywords: - `title`: Widget title. - `created_by`: Display name of the user who created the widget. The response returns the creator's email address in `creator_mail`.
    - `operator` (string, enum: EQ, NEQ, IN, NIN): Identifies the comparison operator you want to use for this filter. Operators aren't case-sensitive. Valid keywords are: `EQ` / `NEQ` - `created_by`: String - `title`: String `IN` / `NIN` - `created_by`: List of strings - `title`: List of strings
    - `value` (): Value that this filter must match. Use a string with `EQ` and `NEQ`, and a list of strings with `IN` and `NIN`.
      - oneOf:
        - (string)
        - (array of string)
      - (): Value that this filter must match. Use a string with `EQ` and `NEQ`, and a list of strings with `IN` and `NIN`.
  - `search_from` (integer, minimum 0, default `0`): Zero-based index of the first widget to return. Default is 0.
  - `search_to` (integer, default `100`): Index of the last widget to return (exclusive). Default is 100. The difference between `search_to` and `search_from` must be greater than 0 and no more than 100.
Responses:
- 200: OK
  - `objects` (array of object)
    - `widgets_data` (array of object)
      - `additional_info` (object)
        - `filter_schema` (object): Schema of the widget output columns that dashboard filters can apply to. Present only for widgets that support dashboard filters.
          - `columns` (array of object)
            - `enum_values` (array of string): Allowed values, for enum columns.
            - `name` (string): Column name.
            - `type` (string): Column data type.
          - `version` (integer): Schema version.
        - `query_tables` (array of string)
        - `query_uses_library` (boolean)
      - `creation_time` (integer)
      - `creator_mail` (string)
      - `data` (object)
        - `gridRawStorageInfo` (object)
          - `coldefs` (object)
          - `columnWidth` (integer)
          - `rowHeight` (string)
          - `sort` (string)
        - `phrase` (string)
        - `time_frame` (object)
          - `relativeTime` (integer)
        - `viewOptions` (object)
          - `commands` (array of object)
          - `type` (string)
      - `description` (string)
      - `is_predefined` (boolean): Indicates whether the widget is a predefined widget (TRUE) or a user-created widget (FALSE). This endpoint doesn't return predefined widgets, so the value is always FALSE.
      - `is_public` (boolean): Indicates whether the widget is public to all users (TRUE) or is restricted to specific users (FALSE).
      - `support_time_range` (boolean)
      - `title` (string)
      - `widget_key` (string)
  - `objects_count` (integer): Number of widgets returned.
  - `objects_type` (string)
- 599: Invalid field or operator.
  - `reply`

[shared B0008]

## Insert or update widgets

> Update or add the widgets retrieved by the Get widgets API.\
> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards > Create Dashboards or Dashboards & Reports > Reports > Create Report Templates

Server: `https://api-yourfqdn`

Tag `Widgets`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/widgets/insert` (post-public_api-v1-widgets-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object)
  - `widgets_data` (array of object): An array of widget details as retrieved by the Get widgets API.
    - `additional_info` (object)
      - `query_tables` (array of string)
      - `query_uses_library` (boolean)
    - `creation_time` (integer)
    - `creator_mail` (string)
    - `data` (object)
      - `gridRawStorageInfo` (object)
        - `coldefs` (object)
        - `columnWidth` (integer)
        - `rowHeight` (string)
        - `sort` (string)
      - `phrase` (string)
      - `time_frame` (object)
        - `relativeTime` (integer)
      - `viewOptions` (object)
        - `commands` (array of object)
        - `type` (string)
    - `description` (string)
    - `support_time_range` (boolean)
    - `title` (string)
    - `widget_key` (string)
Responses:
- 200: OK
  - `added_objects` (array of object): List of widget keys and titles for all widgets successfully added.
    - `key` (string)
    - `title` (string)
  - `errors` (array of object): List of widget keys and error messages for all widgets that failed to be added or updated.
    - `error` (string)
    - `key` (string)
  - `updated_objects` (array of object): List of widget keys and titles for all widgets successfully updated.
    - `key` (string)
    - `title` (string)

[/only]

[only AGENTIX]

**POST** `/public_api/v1/widgets/insert` (post-public_api-v1-widgets-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object)
  - `widgets_data` (array of object): An array of widget details as retrieved by the Get widgets API.
    - `additional_info` (object)
      - `query_tables` (array of string)
      - `query_uses_library` (boolean)
    - `creation_time` (integer)
    - `creator_mail` (string)
    - `data` (object)
      - `gridRawStorageInfo` (object)
        - `coldefs` (object)
        - `columnWidth` ()
        - `rowHeight` (string)
        - `sort` ()
      - `phrase` (string)
      - `time_frame` (object)
        - `relativeTime` (integer)
      - `viewOptions` (object)
        - `commands` (array of object)
        - `type` (string)
    - `description` (string)
    - `support_time_range` (boolean)
    - `title` (string)
    - `widget_key` (string)
Responses:
- 200: OK
  - `added_objects` (array of object): List of widget keys and titles for all widgets successfully added.
    - `key` (string)
    - `title` (string)
  - `errors` (array of object): List of widget keys and error messages for all widgets that failed to be added or updated.
    - `error` (string)
    - `key` (string)
  - `updated_objects` (array of object): List of widget keys and titles for all widgets successfully updated.
    - `key` (string)
    - `title` (string)

[/only]

## Delete widgets

> Delete the widgets retrieved by the Get widgets API.\
> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards or Dashboards & Reports > Reports

Server: `https://api-yourfqdn`

Tag `Widgets`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/widgets/delete` (post-public_api-v1-widgets-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: created_by, title): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `title`: Widget title. - `created_by`: Name of the user who created the widget.
    - `operator` (string): Value that this filter must match. The contents of this field will differ depending on the widget field that you specified for this filter: - `title`, `created_by`: String or list of strings.
    - `value` (enum: EQ, NEQ, IN): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `created_by`: String - `title`: String `IN` - `created_by`: List of strings - `title`: List of strings
Responses:
- 200: OK
  - `objects` (array of string): List of widget IDs of widgets successfully deleted.
  - `objects_count` (integer): Number of widgets deleted.
- 599: Invalid field or operator.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/widgets/delete` (post-public_api-v1-widgets-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: created_by, title): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `title`: Widget title. - `created_by`: Name of the user who created the widget.
    - `operator` (string): Value that this filter must match. The contents of this field will differ depending on the widget field that you specified for this filter: - `title`, `created_by`: String or list of strings.
    - `value` (string, enum: EQ, NEQ, IN): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `created_by`: String - `title`: String `IN` - `created_by`: List of strings - `title`: List of strings
Responses:
- 200: OK
  - `objects` (array of string): List of widget IDs of widgets successfully deleted.
  - `objects_count` (integer): Number of widgets deleted.
- 599: Invalid field or operator.
  - `reply`

[/only]

[shared B0008]
