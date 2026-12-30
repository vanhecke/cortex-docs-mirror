# Widgets

Path: Cortex Cloud APIs > Cortex Platform > Widgets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/widgets
Server: https://api-yourfqdn
API version: Cortex Cloud 2.3
APIs for managing widgets

## Get widgets

> Get widget details by filtering based on the widget title and widget creator.> \
>> \
> **Note:** The endpoint only returns custom XQL widgets. It doesn't return predefined widgets or widgets installed from content packs.> \
>> \
> Each request returns up to 100 widgets. Use `search_from` and `search_to` to page through the results.> \
>> \
> **Required permission:** Dashboards & Reports > Dashboards or Dashboards & Reports > Reports

```yaml
paths:
  "/public_api/v1/widgets/get":
    post:
      summary: Get widgets
      tags:
      - Widgets
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  objects_count:
                    type: integer
                    description: Number of widgets returned.
                  objects:
                    type: array
                    items:
                      type: object
                      properties:
                        widgets_data:
                          type: array
                          items:
                            type: object
                            properties:
                              widget_key:
                                type: string
                              title:
                                type: string
                              creation_time:
                                type: integer
                              description:
                                type: string
                                nullable: true
                              data:
                                type: object
                                properties:
                                  phrase:
                                    type: string
                                  time_frame:
                                    type: object
                                    properties:
                                      relativeTime:
                                        type: integer
                                  viewOptions:
                                    type: object
                                    properties:
                                      type:
                                        type: string
                                      commands:
                                        type: array
                                        items:
                                          type: object
                                  gridRawStorageInfo:
                                    type: object
                                    properties:
                                      sort:
                                        type: string
                                        nullable: true
                                      coldefs:
                                        type: object
                                      rowHeight:
                                        type: string
                                      columnWidth:
                                        type: integer
                                        nullable: true
                              support_time_range:
                                type: boolean
                              additional_info:
                                type: object
                                properties:
                                  query_tables:
                                    type: array
                                    items:
                                      type: string
                                  query_uses_library:
                                    type: boolean
                                  filter_schema:
                                    type: object
                                    nullable: true
                                    description: Schema of the widget output columns that dashboard filters can apply to. Present only for widgets that support dashboard filters.
                                    properties:
                                      version:
                                        type: integer
                                        description: Schema version.
                                      columns:
                                        type: array
                                        items:
                                          type: object
                                          properties:
                                            name:
                                              type: string
                                              description: Column name.
                                            type:
                                              type: string
                                              description: Column data type.
                                            enum_values:
                                              type: array
                                              items:
                                                type: string
                                              description: Allowed values, for enum columns.
                              creator_mail:
                                type: string
                              is_public:
                                type: boolean
                                description: Indicates whether the widget is public to all users (TRUE) or is restricted to specific users (FALSE).
                              is_predefined:
                                type: boolean
                                description: Indicates whether the widget is a predefined widget (TRUE) or a user-created widget (FALSE). This endpoint doesn't return predefined widgets, so the value is always FALSE.
                  objects_type:
                    type: string
        '599':
          description: Invalid field or operator.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
      operationId: post-public_api-v1-widgets-get
      description: "Get widget details by filtering based on the widget title and widget creator.\r\n\r\n**Note:** The endpoint only returns custom XQL widgets. It doesn't return predefined widgets or widgets installed from content packs.\r\n\r\nEach request returns up to 100 widgets. Use `search_from` and `search_to` to page through the results.\r\n\r\n**Required permission:** Dashboards & Reports > Dashboards or Dashboards & Reports > Reports"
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
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - title
                            - created_by
                            description: "Identifies the widget field the filter is matching. Filters are based on the following keywords:\r\n- `title`: Widget title.\r\n- `created_by`: Display name of the user who created the widget. The response returns the creator's email address in `creator_mail`."
                          operator:
                            type: string
                            enum:
                            - EQ
                            - NEQ
                            - IN
                            - NIN
                            description: "Identifies the comparison operator you want to use for this filter. Operators aren't case-sensitive. Valid keywords are:\r\n`EQ` / `NEQ`\r\n- `created_by`: String\r\n- `title`: String\r\n\r\n`IN` / `NIN`\r\n- `created_by`: List of strings\r\n- `title`: List of strings"
                          value:
                            oneOf:
                            - type: string
                            - type: array
                              items:
                                type: string
                            description: Value that this filter must match. Use a string with `EQ` and `NEQ`, and a list of strings with `IN` and `NIN`.
                    search_from:
                      type: integer
                      minimum: 0
                      default: 0
                      description: Zero-based index of the first widget to return. Default is 0.
                    search_to:
                      type: integer
                      default: 100
                      description: Index of the last widget to return (exclusive). Default is 100. The difference between `search_to` and `search_from` must be greater than 0 and no more than 100.
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Insert or update widgets

> Update or add the widgets retrieved by the Get widgets API.\
> \
> **Required permission:** Dashboards & Reports > Dashboards > Create Dashboards or Dashboards & Reports > Reports > Create Report Templates

```yaml
paths:
  "/public_api/v1/widgets/insert":
    post:
      summary: Insert or update widgets
      tags:
      - Widgets
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  added_objects:
                    type: array
                    description: List of widget keys and titles for all widgets successfully added.
                    items:
                      type: object
                      properties:
                        key:
                          type: string
                        title:
                          type: string
                  updated_objects:
                    type: array
                    description: List of widget keys and titles for all widgets successfully updated.
                    items:
                      type: object
                      properties:
                        key:
                          type: string
                        title:
                          type: string
                  errors:
                    type: array
                    description: List of widget keys and error messages for all widgets that failed to be added or updated.
                    items:
                      type: object
                      properties:
                        key:
                          type: string
                        error:
                          type: string
      operationId: post-public_api-v1-widgets-insert
      description: |-
        Update or add the widgets retrieved by the Get widgets API.

        **Required permission:** Dashboards & Reports > Dashboards > Create Dashboards or Dashboards & Reports > Reports > Create Report Templates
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
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: array
                  items:
                    type: object
                    properties:
                      widgets_data:
                        type: array
                        description: An array of widget details as retrieved by the Get widgets API.
                        items:
                          type: object
                          properties:
                            widget_key:
                              type: string
                            title:
                              type: string
                            creation_time:
                              type: integer
                            description:
                              type: string
                              nullable: true
                            data:
                              type: object
                              properties:
                                phrase:
                                  type: string
                                time_frame:
                                  type: object
                                  properties:
                                    relativeTime:
                                      type: integer
                                viewOptions:
                                  type: object
                                  properties:
                                    type:
                                      type: string
                                    commands:
                                      type: array
                                      items:
                                        type: object
                                gridRawStorageInfo:
                                  type: object
                                  properties:
                                    sort:
                                      type: string
                                      nullable: true
                                    coldefs:
                                      type: object
                                    rowHeight:
                                      type: string
                                    columnWidth:
                                      type: integer
                                      nullable: true
                            support_time_range:
                              type: boolean
                            additional_info:
                              type: object
                              properties:
                                query_tables:
                                  type: array
                                  items:
                                    type: string
                                query_uses_library:
                                  type: boolean
                            creator_mail:
                              type: string
```

## Delete widgets

> Delete the widgets retrieved by the Get widgets API.\
> \
> **Required permission:** Dashboards & Reports > Dashboards or Dashboards & Reports > Reports

```yaml
paths:
  "/public_api/v1/widgets/delete":
    post:
      summary: Delete widgets
      tags:
      - Widgets
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  objects_count:
                    type: integer
                    description: Number of widgets deleted.
                  objects:
                    type: array
                    description: List of widget IDs of widgets successfully deleted.
                    items:
                      type: string
        '599':
          description: Invalid field or operator.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
      operationId: post-public_api-v1-widgets-delete
      description: |-
        Delete the widgets retrieved by the Get widgets API.

        **Required permission:** Dashboards & Reports > Dashboards or Dashboards & Reports > Reports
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
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            description: "Identifies the dashboard field the filter is matching. Filters are based on the following keywords:\r\n- `title`: Widget title.\r\n- `created_by`: Name of the user who created the widget."
                            enum:
                            - created_by
                            - title
                          value:
                            description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\r\n`EQ` / `NEQ`\r\n- `created_by`: String\r\n- `title`: String\r\n\r\n`IN`\r\n- `created_by`: List of strings\r\n- `title`: List of strings"
                            enum:
                            - EQ
                            - NEQ
                            - IN
                          operator:
                            type: string
                            description: "Value that this filter must match. The contents of this field will differ depending on the widget field that you specified for this filter:\r\n- `title`, `created_by`: String or list of strings."
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```
