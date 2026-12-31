# Dashboards
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/dashboards, xdr-api/cortex-platform/dashboards, cortex-cloud-api/cortex-platform/dashboards, agentix-api/cortex-agentix/dashboards

APIs for managing Dashboards

## Get dashboards

> Get dashboard details by filtering based on the dashboard name, dashboard ID, time the dashboard was generated, or dashboard source.> \
>> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards>

Server: `https://api-yourfqdn`

Tag `Dashboards`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/dashboards/get` (post-public_api-v1-dashboards-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: dashboard_id, name, time_generated, source): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `dashboard_id`: Dashboard ID. - `name`: Dashboard name. - `time_generated`: Time the dashboard was generated in epoch milliseconds. - `source`: Dashboard source.
    - `operator` (enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `dashboard_id`: Integer - `name`: String - `source`: String `IN` - `dashboard_id`: List of integers - `name`: List of strings - `source`: List of strings `gte` / `lte` - `time_generated`: Integer representing the time the dashboard was generated in epoch milliseconds. - `dashboard_id`: Integer representing the dashboard ID
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
Responses:
- 200: OK
  - `objects` (array of object)
    - `dashboards_data` (array of object)
      - `default_dashboard_id` (integer)
      - `description` (string)
      - `dynamic_layout` (array of object): Dashboard layout in the dynamic layout format. Each item contains a `widget` object and can contain nested `children` items. This field is `null` for dashboards that use only the `layout` format. When the dashboard redesign is enabled and this field has a value, it's used instead of `layout`.
        - `children` (array of object): Nested layout items. Each child has the same structure as its parent item.
        - `widget` (object): Widget placed in this layout item.
          - `data` (object): Widget configuration, such as the widget type, size, and time frame.
          - `key` (string): Widget key.
      - `global_id` (string)
      - `layout` (array of object)
        - `data` (array of object)
          - `data` (object)
            - `alerts_or_incidents` (string)
            - `height` (integer)
            - `params` (array of object)
              - `name` (string)
              - `value` (string)
            - `phrase` (string)
            - `time_frame` (object)
              - `relativeTime` (integer)
            - `type` (string)
            - `viewOptions` (object)
              - `commands` (array of object)
                - `command` (object)
                  - `name` (string)
                  - `op` (string)
                  - `value` (string)
              - `type` (string)
            - `width` (number)
          - `key` (string)
        - `id` (string)
      - `metadata` (object)
        - `params` (array of object)
      - `name` (string)
      - `status` (string)
    - `widgets_data` (array of object)
      - `additional_info` (object)
        - `query_tables` (array of string)
        - `query_uses_library` (boolean)
      - `creation_time` (integer)
      - `creator_mail` (string)
      - `data` (object)
        - `params` (array of object)
          - `name` (string)
          - `value` (string)
        - `phrase` (string)
        - `time_frame` (object)
          - `relativeTime` (integer)
        - `viewOptions` (object)
          - `commands` (array of object)
            - `command` (object)
              - `name` (string)
              - `op` (string)
              - `value` (string)
          - `type` (string)
      - `description` (string)
      - `support_time_range` (boolean)
      - `title` (string)
      - `widget_key` (string)
  - `objects_count` (integer)
  - `objects_type` (string)
- 599: Invalid field or operator.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/dashboards/get` (post-public_api-v1-dashboards-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: dashboard_id, name, time_generated, source): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `dashboard_id`: Dashboard ID. - `name`: Dashboard name. - `time_generated`: Time the dashboard was generated in epoch milliseconds. - `source`: Dashboard source.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `dashboard_id`: Integer - `name`: String - `source`: String `IN` - `dashboard_id`: List of integers - `name`: List of strings - `source`: List of strings `gte` / `lte` - `time_generated`: Integer representing the time the dashboard was generated in epoch milliseconds. - `dashboard_id`: Integer representing the dashboard ID
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
      - oneOf:
        - (string)
        - (integer)
        - (array)
      - (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
Responses:
- 200: OK
  - `objects` (array of object)
    - `dashboards_data` (array of object)
      - `default_dashboard_id` (integer)
      - `description` ()
      - `dynamic_layout` (array of object): Dashboard layout in the dynamic layout format. Each item contains a `widget` object and can contain nested `children` items. This field is `null` for dashboards that use only the `layout` format. When the dashboard redesign is enabled and this field has a value, it's used instead of `layout`.
        - `children` (array of object): Nested layout items. Each child has the same structure as its parent item.
        - `widget` (object): Widget placed in this layout item.
          - `data` (object): Widget configuration, such as the widget type, size, and time frame.
          - `key` (string): Widget key.
      - `global_id` (string)
      - `layout` (array of object)
        - `data` (array of object)
          - `data` (object)
            - `alerts_or_incidents` (string)
            - `height` (integer)
            - `params` (array of object)
              - `name` (string)
              - `value` (string)
            - `phrase` (string)
            - `time_frame` (object)
              - `relativeTime` (integer)
            - `type` (string)
            - `viewOptions` (object)
              - `commands` (array of object)
                - `command` (object)
                  - `name` (string)
                  - `op` (string)
                  - `value` (string)
              - `type` (string)
            - `width` (integer)
          - `key` (string)
        - `id` (string)
      - `metadata` (object)
        - `params` (array of object)
      - `name` (string)
      - `status` (string)
    - `widgets_data` (array of object)
      - `additional_info` (object)
        - `query_tables` (array of string)
        - `query_uses_library` (boolean)
      - `creation_time` (integer)
      - `creator_mail` (string)
      - `data` (object)
        - `params` (array of object)
          - `name` (string)
          - `value` (string)
        - `phrase` (string)
        - `time_frame` (object)
          - `relativeTime` (integer)
        - `viewOptions` (object)
          - `commands` (array of object)
            - `command` (object)
              - `name` (string)
              - `op` (string)
              - `value` (string)
          - `type` (string)
      - `description` (string)
      - `support_time_range` (boolean)
      - `title` (string)
      - `widget_key` (string)
  - `objects_count` (integer)
  - `objects_type` (string)
- 599: Invalid field or operator.
  - `reply`

[/only]

[shared B0008]

## Insert or update dashboards

> Add or update the dashboards retrieved by the Get dashboards API.\
> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards

Server: `https://api-yourfqdn`

Tag `Dashboards`

[only XSIAM AGENTIX]

**POST** `/public_api/v1/dashboards/insert` (post-public_api-v1-dashboards-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dashboards_data` (array of object): An array of dashboard details as retrieved by the Get dashboards API.
    - `default_dashboard_id` (integer)
    - `description` (string): Dashboard description.
    - `dynamic_layout` (array of object): (Optional) Dashboard layout in the dynamic layout format, as returned by the Get dashboards API. Must be an array of objects. You must still include `layout`. Importing a dashboard that uses the dynamic layout format fails if the dashboard redesign isn't enabled.
      - `children` (array of object): Nested layout items. Each child has the same structure as its parent item.
      - `widget` (object): Widget placed in this layout item.
        - `data` (object): Widget configuration, such as the widget type, size, and time frame.
        - `key` (string): Widget key.
    - `global_id` (string): **Note:** If no global ID is added in the request data, there might be errors with the global ID listed as "None".
    - `layout` (array of object)
      - `data` (array of object)
        - `data` (object)
          - `alerts_or_incidents` (string)
          - `height` (integer)
          - `time_frame` (object)
            - `relativeTime` (integer)
          - `type` (string)
          - `width` (integer)
        - `key` (string)
      - `id` (string)
    - `metadata` (object)
      - `params` (array of object)
    - `name` (string): Dashboard name.
    - `status` (string): Dashboard status.
  - `widgets_data` (array of object): An array of relevant XQL widget details as retrieved by the Get dashboards API.
    - `additional_info` (object)
      - `query_tables` (array of string)
      - `query_uses_library` (boolean)
    - `creation_time` (integer)
    - `creator_mail` (string)
    - `data` (object)
      - `phrase` (string)
      - `time_frame` (object)
        - `relativeTime` (integer)
      - `viewOptions` (object)
        - `commands` (array of object)
        - `type` (string)
    - `description` ()
    - `support_time_range` (boolean)
    - `title` (string)
    - `widget_key` (string)
Responses:
- 200: OK
  - `added_objects` (array of object): Array listing the the global ID and internal ID of the objects added.
    - `global_id` (string)
    - `internal_id` (integer)
  - `errors` (array of object): List of errors including the global ID and the error message.
    - `error` (string)
    - `global_id` (string)
  - `updated_objects` (array of object): Array listing the the global ID and internal ID of the objects updated.
    - `global_id` (string)
    - `internal_id` (integer)

[/only]

[only XDR CLOUD]

**POST** `/public_api/v1/dashboards/insert` (post-public_api-v1-dashboards-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `dashboards_data` (array of object): An array of dashboard details as retrieved by the Get dashboards API.
    - `default_dashboard_id` (integer)
    - `description` (string): Dashboard description.
    - `dynamic_layout` (array of object): (Optional) Dashboard layout in the dynamic layout format, as returned by the Get dashboards API. Must be an array of objects. You must still include `layout`. Importing a dashboard that uses the dynamic layout format fails if the dashboard redesign isn't enabled.
      - `children` (array of object): Nested layout items. Each child has the same structure as its parent item.
      - `widget` (object): Widget placed in this layout item.
        - `data` (object): Widget configuration, such as the widget type, size, and time frame.
        - `key` (string): Widget key.
    - `global_id` (string): **Note:** If no global ID is added in the request data, there might be errors with the global ID listed as "None".
    - `layout` (array of object)
      - `data` (array of object)
        - `data` (object)
          - `alerts_or_incidents` (string)
          - `height` (integer)
          - `time_frame` (object)
            - `relativeTime` (integer)
          - `type` (string)
          - `width` (integer)
        - `key` (string)
      - `id` (string)
    - `metadata` (object)
      - `params` (array of object)
    - `name` (string): Dashboard name.
    - `status` (string): Dashboard status.
  - `widgets_data` (array of object): An array of relevant XQL widget details as retrieved by the Get dashboards API.
    - `additional_info` (object)
      - `query_tables` (array of string)
      - `query_uses_library` (boolean)
    - `creation_time` (integer)
    - `creator_mail` (string)
    - `data` (object)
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
  - `added_objects` (array of object): Array listing the the global ID and internal ID of the objects added.
    - `global_id` (string)
    - `internal_id` (integer)
  - `errors` (array of object): List of errors including the global ID and the error message.
    - `error` (string)
    - `global_id` (string)
  - `updated_objects` (array of object): Array listing the the global ID and internal ID of the objects updated.
    - `global_id` (string)
    - `internal_id` (integer)

[/only]

## Delete dashboards

> Delete the dashboards retrieved by the Get dashboards API.\
> \
> \*\*Required permission:\*\* Dashboards & Reports > Dashboards

Server: `https://api-yourfqdn`

Tag `Dashboards`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/dashboards/delete` (post-public_api-v1-dashboards-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: dashboard_id): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `dashboard_id`: Dashboard ID. - `name`: Dashboard name. - `time_generated`: Time the dashboard was generated in epoch milliseconds. - `source`: Dashboard source.
    - `operator` (enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `dashboard_id`: Integer - `name`: String - `source`: String `IN` - `dashboard_id`: List of integers - `name`: List of strings - `source`: List of strings `gte` / `lte` - `time_generated`: Integer representing the time the dashboard was generated in epoch milliseconds. - `dashboard_id`': Integer representing the dashboard ID.
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): List of global IDs and internal IDs that were not deleted and the error messages explaining why.
      - `error` (string)
      - `global_id` (string)
      - `internal_id` (integer)
    - `succeeded_items` (array of object): List of the global ID and internal ID of dashboards successfully deleted.
      - `global_id` (string)
      - `internal_id` (integer)
  - `objects_count` (integer)
- 599: Invalid field or operator.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/dashboards/delete` (post-public_api-v1-dashboards-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: dashboard_id): Identifies the dashboard field the filter is matching. Filters are based on the following keywords: - `dashboard_id`: Dashboard ID. - `name`: Dashboard name. - `time_generated`: Time the dashboard was generated in epoch milliseconds. - `source`: Dashboard source.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `dashboard_id`: Integer - `name`: String - `source`: String `IN` - `dashboard_id`: List of integers - `name`: List of strings - `source`: List of strings `gte` / `lte` - `time_generated`: Integer representing the time the dashboard was generated in epoch milliseconds. - `dashboard_id`': Integer representing the dashboard ID.
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
      - oneOf:
        - (string)
        - (integer)
        - (array)
      - (): Value that this filter must match. The contents of this field will differ depending on the dashboard field that you specified for this filter: - `name`, `source`: String or list of strings. - `time_generated`: Integer. - `dashboard_id`: Integer or list of integers.
Responses:
- 200: OK
  - `objects` (object)
    - `failures_items` (array of object): List of global IDs and internal IDs that were not deleted and the error messages explaining why.
      - `error` (string)
      - `global_id` (string)
      - `internal_id` (integer)
    - `succeeded_items` (array of object): List of the global ID and internal ID of dashboards successfully deleted.
      - `global_id` (string)
      - `internal_id` (integer)
  - `objects_count` (integer)
- 599: Invalid field or operator.
  - `reply`

[/only]

[shared B0008]
