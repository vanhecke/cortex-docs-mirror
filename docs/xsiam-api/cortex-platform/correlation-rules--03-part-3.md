# Correlation Rules

Path: Cortex XSIAM APIs > Cortex Platform > Correlation Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/correlation-rules
Part: 3 of 6
```yaml
paths:
  "/public_api/v1/correlations/get":
    post:
      tags:
      - Correlation Rules
      summary: Get Correlation Rules
      description: "Return a list of correlation rules. You can return all correlation rules or filter results. You can also return extended results with all details included.\r\n- The response is concatenated using AND condition (OR is not supported).\r\n- The maximum result set size is >100.\r\n- Offset is the zero-based number of incidents from the start of the result set.\r\n\r\n**Note:** This endpoint only returns custom correlation rules, such as rules created in the UI or through the API. Correlation rules installed from content packs (Marketplace) aren't returned.\r\n\r\nRequires the granular RBAC permission for this feature.\r\n"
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
      operationId: post-public_api-v1-correlations-get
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
                    extended_view:
                      type: boolean
                      description: Whether to also return `created_by`, `insert_time`, `modify_time`, and `hits` for each correlation rule. Defaults to `false`.
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            enum:
                            - rule_id
                            - name
                            - severity
                            - xql_query
                            - is_enabled
                            - description
                            - alert_name
                            - alert_category
                            - alert_description
                            - alert_fields
                            - execution_mode
                            - search_window
                            - simple_schedule
                            - timezone
                            - crontab
                            - suppression_enabled
                            - suppression_duration
                            - suppression_fields
                            - dataset
                            - user_defined_severity
                            - user_defined_category
                            - mitre_defs
                            - investigation_query_link
                            - drilldown_query_timeframe
                            - mapping_strategy
                            - alert_domain
                            - alert_type
                            - action
                            description: "Identifies the correlation rule field the filter is matching. Filters are based on the following keywords:\r\n- `rule_id`: Correlation rule ID.\r\n- `name`: Correlation rule name.\r\n- `severity`: Correlation rule severity.\r\n- `xql_query`: Correlation rule XQL query.\r\n- `is_enabled`: Whether the correlation rule is enabled or disabled.\r\n- `description`: Correlation rule description.\r\n- `alert_name`: Alert name.\r\n- `alert_category`: Alert category.\r\n- `alert_description`: Alert description.\r\n- `alert_fields`: Alert fields.\r\n- `execution_mode`: Whether execution mode is scheduled or real time.\r\n- `search_window`: Amount of time for search window.\r\n- `simple_schedule`: Correlation rule schedule.\r\n- `timezone`: Correlation rule timezone.\r\n- `crontab`: Linux scheduling for correlation rule.\r\n- `suppression_enabled`: Whether suppression is enabled for correlation rule.\r\n- `suppression_duration`: Duration of correlation rule suppression.\r\n- `suppression_fields`: Suppression fields.\r\n- `dataset`: Correlation rule dataset.\r\n- `user_defined_severity`: User-defined severity.\r\n- `user_defined_category`: User-defined category.\r\n- `mitre_defs`: MITRE definitions.\r\n- `investigation_query_link`: Investigation query link.\r\n- `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert.\r\n- `mapping_strategy`: Whether the mapping strategy is auto or custom.\r\n- `alert_domain`: Alert domain.\r\n- `alert_type`: Alert type.\r\n- `action`: Correlation rule action."
                          operator:
                            enum:
                            - EQ
                            - NEQ
                            - IN
                            - GTE
                            - LTE
                            description: "Identifies the comparison operator you want to use for this filter. Valid keywords are:\r\n`EQ` / `NEQ`\r\n- `rule_id`: Integer\r\n- `name`: String\r\n- `severity`: String\r\n- `xql_query`: String\r\n- `is_enabled`: Boolean\r\n- `description`: String\r\n- `alert_name`: String\r\n- `alert_category`: String\r\n- `alert_description`: String\r\n- `alert_fields`: String or dictionary\r\n- `execution_mode`: String\r\n- `search_window`: String\r\n- `simple_schedule`: String\r\n- `timezone`: String\r\n- `crontab`: String\r\n- `suppression_enabled`: Boolean\r\n- `suppression_duration`: String\r\n- `dataset`: String\r\n- `user_defined_severity`: String\r\n- `user_defined_category`: String\r\n- `investigation_query_link`: String\r\n- `drilldown_query_timeframe`: String\r\n- `mapping_strategy`: String\r\n- `alert_domain`: String\r\n- `alert_type`: String\r\n- `action`: String\r\n`IN`\r\n- `suppression_fields`: List of strings\r\n- `mitre_defs`: List of strings"
                          value:
                            oneOf:
                            - type: string
                            - type: array
                              items: {}
                            - type: boolean
                            - type: integer
                            description: "Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter:\r\n- `rule_id`: Integer, the correlation rule ID.\r\n- `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String.\r\n- `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`.\r\n- `is_enabled`: Boolean: `true` or `false`.\r\n- `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`.\r\n- `alert_fields`: Dictionary.\r\n- `execution_mode`: String, can be one of the following: `scheduled` or `real_time`.\r\n- `search_window`: String, for example: \"2 hours\".\r\n- `simple_schedule`: String, for example: \"5 minutes\".\r\n- `timezone`: String, for example: \"Asia/Jerusalem\".\r\n- `crontab`: String, for example: \"*/10 * * * *\".\r\n- `suppression_enabled`: Boolean: `true` or `false`.\r\n- `suppression_fields`: List of strings.\r\n- `mitre_defs`: List of strings or dictionary.\r\n- `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`.\r\n- `mapping_strategy`: String, can be one of the following: `auto` or `custom`.\r\n- `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name.\r\n- `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`.\r\n- `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`."
                            items: {}
                    search_from:
                      type: integer
                      description: "Integer representing the starting offset within the query result set from which you want correlation rules returned.\r\nCorrelation rules are returned as a zero-based list. Any correlation rule indexed less than this value is not returned in the final result set and defaults to zero."
                    search_to:
                      type: integer
                      description: "Integer representing the end offset within the result set after which you do not want correlation rules returned.\r\nCorrelation rules that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all correlation rules to the end of the list."
        required: false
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
                    description: Number of correlation rules returned.
                  objects:
                    type: array
                    items:
                      type: object
                      properties:
                        rule_id:
                          type: integer
                          description: Correlation rule ID.
                        name:
                          type: string
                          description: Correlation rule name.
                        severity:
                          type: string
                          nullable: true
                          enum:
                          - SEV_010_INFO
                          - SEV_020_LOW
                          - SEV_030_MEDIUM
                          - SEV_040_HIGH
                          - SEV_050_CRITICAL
                          - SEV_090_UNKNOWN
                          - User Defined
                          description: Correlation rule severity.
                        xql_query:
                          type: string
                          description: Correlation rule XQL query.
                        is_enabled:
                          type: boolean
                          description: Whether the correlation rule is enabled.
                        description:
                          type: string
                          nullable: true
                          description: Correlation rule description.
                        alert_name:
                          type: string
                          nullable: true
                          description: Alert name.
                        alert_category:
                          type: string
                          nullable: true
                          enum:
                          - OTHER
                          - PERSISTENCE
                          - EVASION
                          - TAMPERING
                          - FILE_TYPE_OBFUSCATION
                          - PRIVILEGE_ESCALATION
                          - CREDENTIAL_ACCESS
                          - LATERAL_MOVEMENT
                          - EXECUTION
                          - COLLECTION
                          - EXFILTRATION
                          - INFILTRATION
                          - DROPPER
                          - FILE_PRIVILEGE_MANIPULATION
                          - RECONNAISSANCE
                          - DISCOVERY
                          - User Defined
                          description: Alert category.
                        alert_type:
                          type: string
                          nullable: true
                          enum:
                          - Unclassified
                          - Ingestion
                          - Collection
                          - Parsing
                          - Event_Forwarding
                          - Correlation
                          description: Alert type.
                        alert_description:
                          type: string
                          nullable: true
                          description: Alert description.
                        alert_domain:
                          type: string
                          nullable: true
                          description: Alert domain.
                        alert_fields:
                          type: object
                          nullable: true
                          additionalProperties: {}
                          description: Mapping of alert fields to fields in the XQL query results.
                        execution_mode:
                          type: string
                          enum:
                          - SCHEDULED
                          - REAL_TIME
                          description: Correlation rule execution mode.
                        search_window:
                          type: string
                          nullable: true
                          description: Time range that each scheduled run of the rule queries.
                        simple_schedule:
                          type: string
                          nullable: true
                          description: Correlation rule schedule.
                        timezone:
                          type: string
                          nullable: true
                          description: Time zone for the schedule.
                        crontab:
                          type: string
                          nullable: true
                          description: Schedule of the correlation rule, as a cron expression.
                        suppression_enabled:
                          type: boolean
                          description: Whether alert suppression is enabled.
                        suppression_duration:
                          type: string
                          nullable: true
                          description: How long duplicate alerts are suppressed.
                        suppression_fields:
                          type: array
                          nullable: true
                          items:
                            type: string
                          description: Fields whose values identify duplicate alerts for suppression.
                        dataset:
                          type: string
                          description: Destination of the correlation rule results.
                        user_defined_severity:
                          type: string
                          nullable: true
                          description: Field in the XQL query results that sets the alert severity.
                        user_defined_category:
                          type: string
                          nullable: true
                          description: Field in the XQL query results that sets the alert category.
                        mitre_defs:
                          type: object
                          nullable: true
                          additionalProperties: {}
                          description: MITRE ATT&CK tactics and techniques associated with the correlation rule.
                        investigation_query_link:
                          type: string
                          nullable: true
                          description: XQL query to use for investigating the generated alerts.
                        drilldown_query_timeframe:
                          type: string
                          nullable: true
                          enum:
                          - QUERY
                          - ALERT
                          description: Time frame of the drilldown query.
                        mapping_strategy:
                          type: string
                          nullable: true
                          enum:
                          - AUTO
                          - CUSTOM
                          description: How the XQL query results are mapped to alert fields.
                        action:
                          type: string
                          nullable: true
                          enum:
                          - ALERTS
                          - DATASET
                          - LOOKUP_ADD
                          - LOOKUP_DELETE
                          description: Where the correlation rule sends its results.
                        lookup_mapping:
                          type: array
                          nullable: true
                          items:
                            type: object
                            properties:
                              lookup_field:
                                type: string
                                description: Name of the field in the lookup dataset.
                              mapped_val:
                                type: string
                                description: Name of the field in the XQL query results whose value is written to `lookup_field`.
                              db_type:
                                type: string
                                description: Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
                                enum:
                                - string
                                - numeric
                                - float
                                - datetime
                                - boolean
                                - dict
                                - json
                              is_unique:
                                type: boolean
                                description: Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
                            required:
                            - lookup_field
                            - mapped_val
                            - db_type
                          description: Mapping of lookup dataset fields to fields in the XQL query results.
                        created_by:
                          type: string
                          nullable: true
                          description: User or API key that created the correlation rule. Returned only when `extended_view` is `true`.
                        insert_time:
                          type: integer
                          nullable: true
                          description: Time the correlation rule was created, in epoch milliseconds. Returned only when `extended_view` is `true`.
                        modify_time:
                          type: integer
                          nullable: true
                          description: Time the correlation rule was last modified, in epoch milliseconds. Returned only when `extended_view` is `true`.
                        hits:
                          type: integer
                          nullable: true
                          description: Number of times the correlation rule has generated results. Returned only when `extended_view` is `true`.
                    description: Correlation rules that match the filters. Each object uses the same fields as the insert request, so you can edit it and send it back to update the rule.
                  objects_type:
                    type: string
                    description: Type of the returned objects. Always `correlations`.
        '400':
          description: Bad Request. Got invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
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
