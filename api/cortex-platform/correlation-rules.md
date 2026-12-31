# Correlation Rules
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/correlation-rules, xdr-api/cortex-platform/correlation-rules, cortex-cloud-api/cortex-platform/correlation-rules, agentix-api/cortex-agentix/correlation-rules

APIs for managing Correlation Rules

## Get Correlation Rules

> Return a list of correlation rules. You can return all correlation rules or filter results. You can also return extended results with all details included.> \
> \- The response is concatenated using AND condition (OR is not supported).> \
> \- The maximum result set size is >100.> \
> \- Offset is the zero-based number of incidents from the start of the result set.> \
>> \
> \*\*Note:\*\* This endpoint only returns custom correlation rules, such as rules created in the UI or through the API. Correlation rules installed from content packs (Marketplace) aren't returned.> \
>> \
> Requires the granular RBAC permission for this feature.>

Server: `https://api-yourfqdn`

Tag `Correlation Rules`

[only XSIAM]

**POST** `/public_api/v1/correlations/get` (post-public_api-v1-correlations-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean): Whether to also return `created_by`, `insert_time`, `modify_time`, and `hits` for each correlation rule. Defaults to `false`.
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want correlation rules returned. Correlation rules are returned as a zero-based list. Any correlation rule indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want correlation rules returned. Correlation rules that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all correlation rules to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object): Correlation rules that match the filters. Each object uses the same fields as the insert request, so you can edit it and send it back to update the rule.
    - `action` (string, enum: ALERTS, DATASET, LOOKUP_ADD, LOOKUP_DELETE): Where the correlation rule sends its results.
    - `alert_category` (string, enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY, User Defined): Alert category.
    - `alert_description` (string): Alert description.
    - `alert_domain` (string): Alert domain.
    - `alert_fields` (object): Mapping of alert fields to fields in the XQL query results.
      - (any key: )
    - `alert_name` (string): Alert name.
    - `alert_type` (string, enum: Unclassified, Ingestion, Collection, Parsing, Event_Forwarding, Correlation): Alert type.
    - `created_by` (string): User or API key that created the correlation rule. Returned only when `extended_view` is `true`.
    - `crontab` (string): Schedule of the correlation rule, as a cron expression.
    - `dataset` (string): Destination of the correlation rule results.
    - `description` (string): Correlation rule description.
    - `drilldown_query_timeframe` (string, enum: QUERY, ALERT): Time frame of the drilldown query.
    - `execution_mode` (string, enum: SCHEDULED, REAL_TIME): Correlation rule execution mode.
    - `hits` (integer): Number of times the correlation rule has generated results. Returned only when `extended_view` is `true`.
    - `insert_time` (integer): Time the correlation rule was created, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `investigation_query_link` (string): XQL query to use for investigating the generated alerts.
    - `is_enabled` (boolean): Whether the correlation rule is enabled.
    - `lookup_mapping` (array of object): Mapping of lookup dataset fields to fields in the XQL query results.
      - `db_type` (string, required, enum: string, numeric, float, datetime, boolean, dict, json): Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
      - `is_unique` (boolean): Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
      - `lookup_field` (string, required): Name of the field in the lookup dataset.
      - `mapped_val` (string, required): Name of the field in the XQL query results whose value is written to `lookup_field`.
    - `mapping_strategy` (string, enum: AUTO, CUSTOM): How the XQL query results are mapped to alert fields.
    - `mitre_defs` (object): MITRE ATT&CK tactics and techniques associated with the correlation rule.
      - (any key: )
    - `modify_time` (integer): Time the correlation rule was last modified, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `name` (string): Correlation rule name.
    - `rule_id` (integer): Correlation rule ID.
    - `search_window` (string): Time range that each scheduled run of the rule queries.
    - `severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN, User Defined): Correlation rule severity.
    - `simple_schedule` (string): Correlation rule schedule.
    - `suppression_duration` (string): How long duplicate alerts are suppressed.
    - `suppression_enabled` (boolean): Whether alert suppression is enabled.
    - `suppression_fields` (array of string): Fields whose values identify duplicate alerts for suppression.
    - `timezone` (string): Time zone for the schedule.
    - `user_defined_category` (string): Field in the XQL query results that sets the alert category.
    - `user_defined_severity` (string): Field in the XQL query results that sets the alert severity.
    - `xql_query` (string): Correlation rule XQL query.
  - `objects_count` (integer): Number of correlation rules returned.
  - `objects_type` (string): Type of the returned objects. Always `correlations`.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only XDR CLOUD]

**POST** `/public_api/v1/correlations/get` (post-public_api-v1-correlations-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean): Whether to also return `created_by`, `insert_time`, `modify_time`, and `hits` for each correlation rule. Defaults to `false`.
  - `filters` (array of object): An array of filter fields.
    - `field` (enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
      - oneOf:
        - (string)
        - (boolean)
        - (array of )
      - (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want correlation rules returned. Correlation rules are returned as a zero-based list. Any correlation rule indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want correlation rules returned. Correlation rules that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all correlation rules to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object): Correlation rules that match the filters. Each object uses the same fields as the insert request, so you can edit it and send it back to update the rule.
    - `action` (string, enum: ALERTS, DATASET, LOOKUP_ADD, LOOKUP_DELETE): Where the correlation rule sends its results.
    - `alert_category` (string, enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY, User Defined): Alert category.
    - `alert_description` (string): Alert description.
    - `alert_domain` (string): Alert domain.
    - `alert_fields` (object): Mapping of alert fields to fields in the XQL query results.
      - (any key: )
    - `alert_name` (string): Alert name.
    - `alert_type` (string, enum: Unclassified, Ingestion, Collection, Parsing, Event_Forwarding, Correlation): Alert type.
    - `created_by` (string): User or API key that created the correlation rule. Returned only when `extended_view` is `true`.
    - `crontab` (string): Schedule of the correlation rule, as a cron expression.
    - `dataset` (string): Destination of the correlation rule results.
    - `description` (string): Correlation rule description.
    - `drilldown_query_timeframe` (string, enum: QUERY, ALERT): Time frame of the drilldown query.
    - `execution_mode` (string, enum: SCHEDULED, REAL_TIME): Correlation rule execution mode.
    - `hits` (integer): Number of times the correlation rule has generated results. Returned only when `extended_view` is `true`.
    - `insert_time` (integer): Time the correlation rule was created, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `investigation_query_link` (string): XQL query to use for investigating the generated alerts.
    - `is_enabled` (boolean): Whether the correlation rule is enabled.
    - `lookup_mapping` (array of object): Mapping of lookup dataset fields to fields in the XQL query results.
      - `db_type` (string, required, enum: string, numeric, float, datetime, boolean, dict, json): Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
      - `is_unique` (boolean): Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
      - `lookup_field` (string, required): Name of the field in the lookup dataset.
      - `mapped_val` (string, required): Name of the field in the XQL query results whose value is written to `lookup_field`.
    - `mapping_strategy` (string, enum: AUTO, CUSTOM): How the XQL query results are mapped to alert fields.
    - `mitre_defs` (object): MITRE ATT&CK tactics and techniques associated with the correlation rule.
      - (any key: )
    - `modify_time` (integer): Time the correlation rule was last modified, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `name` (string): Correlation rule name.
    - `rule_id` (integer): Correlation rule ID.
    - `search_window` (string): Time range that each scheduled run of the rule queries.
    - `severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN, User Defined): Correlation rule severity.
    - `simple_schedule` (string): Correlation rule schedule.
    - `suppression_duration` (string): How long duplicate alerts are suppressed.
    - `suppression_enabled` (boolean): Whether alert suppression is enabled.
    - `suppression_fields` (array of string): Fields whose values identify duplicate alerts for suppression.
    - `timezone` (string): Time zone for the schedule.
    - `user_defined_category` (string): Field in the XQL query results that sets the alert category.
    - `user_defined_severity` (string): Field in the XQL query results that sets the alert severity.
    - `xql_query` (string): Correlation rule XQL query.
  - `objects_count` (integer): Number of correlation rules returned.
  - `objects_type` (string): Type of the returned objects. Always `correlations`.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/correlations/get` (post-public_api-v1-correlations-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `extended_view` (boolean): Whether to also return `created_by`, `insert_time`, `modify_time`, and `hits` for each correlation rule. Defaults to `false`.
  - `filters` (array of object): An array of filter fields.
    - `field` (string, enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
      - oneOf:
        - (string)
        - (boolean)
        - (array)
      - (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
  - `search_from` (integer): Integer representing the starting offset within the query result set from which you want correlation rules returned. Correlation rules are returned as a zero-based list. Any correlation rule indexed less than this value is not returned in the final result set and defaults to zero.
  - `search_to` (integer): Integer representing the end offset within the result set after which you do not want correlation rules returned. Correlation rules in the correlation rules list that are indexed higher than this value are not returned in the final results set. Defaults to >100, which returns all correlation rules to the end of the list.
Responses:
- 200: OK
  - `objects` (array of object): Correlation rules that match the filters. Each object uses the same fields as the insert request, so you can edit it and send it back to update the rule.
    - `action` (string, enum: ALERTS, DATASET, LOOKUP_ADD, LOOKUP_DELETE): Where the correlation rule sends its results.
    - `alert_category` (string, enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY, User Defined): Alert category.
    - `alert_description` (string): Alert description.
    - `alert_domain` (string): Alert domain.
    - `alert_fields` (object): Mapping of alert fields to fields in the XQL query results.
    - `alert_name` (string): Alert name.
    - `alert_type` (string, enum: Unclassified, Ingestion, Collection, Parsing, Event_Forwarding, Correlation): Alert type.
    - `created_by` (string): User or API key that created the correlation rule. Returned only when `extended_view` is `true`.
    - `crontab` (string): Schedule of the correlation rule, as a cron expression.
    - `dataset` (string): Destination of the correlation rule results.
    - `description` (string): Correlation rule description.
    - `drilldown_query_timeframe` (string, enum: QUERY, ALERT): Time frame of the drilldown query.
    - `execution_mode` (string, enum: SCHEDULED, REAL_TIME): Correlation rule execution mode.
    - `hits` (integer): Number of times the correlation rule has generated results. Returned only when `extended_view` is `true`.
    - `insert_time` (integer): Time the correlation rule was created, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `investigation_query_link` (string): XQL query to use for investigating the generated alerts.
    - `is_enabled` (boolean): Whether the correlation rule is enabled.
    - `lookup_mapping` (array of object): Mapping of lookup dataset fields to fields in the XQL query results.
      - `db_type` (string, required, enum: string, numeric, float, datetime, boolean, dict, json): Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
      - `is_unique` (boolean): Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
      - `lookup_field` (string, required): Name of the field in the lookup dataset.
      - `mapped_val` (string, required): Name of the field in the XQL query results whose value is written to `lookup_field`.
    - `mapping_strategy` (string, enum: AUTO, CUSTOM): How the XQL query results are mapped to alert fields.
    - `mitre_defs` (object): MITRE ATT&CK tactics and techniques associated with the correlation rule.
    - `modify_time` (integer): Time the correlation rule was last modified, in epoch milliseconds. Returned only when `extended_view` is `true`.
    - `name` (string): Correlation rule name.
    - `rule_id` (integer): Correlation rule ID.
    - `search_window` (string): Time range that each scheduled run of the rule queries.
    - `severity` (string, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN, User Defined): Correlation rule severity.
    - `simple_schedule` (string): Correlation rule schedule.
    - `suppression_duration` (string): How long duplicate alerts are suppressed.
    - `suppression_enabled` (boolean): Whether alert suppression is enabled.
    - `suppression_fields` (array of string): Fields whose values identify duplicate alerts for suppression.
    - `timezone` (string): Time zone for the schedule.
    - `user_defined_category` (string): Field in the XQL query results that sets the alert category.
    - `user_defined_severity` (string): Field in the XQL query results that sets the alert severity.
    - `xql_query` (string): Correlation rule XQL query.
  - `objects_count` (integer): Number of correlation rules returned.
  - `objects_type` (string): Type of the returned objects. Always `correlations`.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]

## Insert or update Correlation Rules

> Insert new Correlation Rules or update existing Correlation Rules.\
> \
> \*\*Note:\*\* The correlation rule \`rule\_id\` is tenant specific and can't be used across tenants. Inserting Correlation Rules with the same \`rule\_id\` as an existing Correlation Rule on that tenant will overwrite the existing Correlation Rule.\
> \
> To create a new correlation rule, omit \`rule\_id\`. If you specify a \`rule\_id\` that doesn't exist on the tenant, the request fails for that rule.\
> \
> \*\*Note:\*\* This endpoint only applies to custom correlation rules, such as rules created in the UI or through the API. You can't create or update correlation rules installed from content packs (Marketplace).\
> \
> \*\*Note:\*\* Each correlation rule must include all required fields, even if you don't use them. For fields you don't use, send \`null\` or an empty value. The following required fields can't be empty: \`name\`, \`xql\_query\`, \`dataset\`, \`is\_enabled\`, \`suppression\_enabled\`, and \`execution\_mode\`. If a required field is missing, the request fails for that rule. The \`action\`, \`alert\_domain\`, \`alert\_type\`, \`lookup\_mapping\`, and \`rule\_id\` fields are optional.\
> \
> Some fields depend on the values of other fields. For example, \`severity\` is required when \`action\` is \`ALERTS\`, and \`crontab\` is required when \`execution\_mode\` is \`SCHEDULED\`. Fields that don't apply to the rule must be \`null\` or empty. See the field descriptions for details.\
> \
> The request returns HTTP 200 if all rules succeed, 207 if some rules fail, and 400 if all rules fail. Each failed rule is listed in \`errors\` with its index in the request and the reason it failed.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Correlation Rules`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/correlations/insert` (post-public_api-v1-correlations-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object, required): List of correlation rules to create or update.
  - `action` (string, enum: ALERTS, DATASET, LOOKUP_ADD, LOOKUP_DELETE): Where the correlation rule sends its results: - `ALERTS`: Generate alerts. `dataset` must be `alerts`. - `DATASET`: Write the results to the dataset named in `dataset`. - `LOOKUP_ADD`: Add the results to the lookup dataset named in `dataset`. Requires `lookup_mapping`. - `LOOKUP_DELETE`: Delete matching rows from the lookup dataset named in `dataset`. Requires `lookup_mapping`. If you omit this field or set it to `null`, the action is `ALERTS` when `dataset` is `alerts`, and `DATASET` otherwise. To write to a lookup dataset, you must set `action` explicitly.
  - `alert_category` (string, required, enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY, User Defined): Category of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. If you set `User Defined`, you must also set `user_defined_category`. Can't be used together with `alert_type`.
  - `alert_description` (string, required): Description of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
  - `alert_domain` (string): Domain of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. The built-in domains are `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, and `DOMAIN_IT`, and your tenant can include custom domains. Domains other than `DOMAIN_SECURITY` require a Cortex license. If you omit this field or set it to `null` when `dataset` is `alerts`, the domain is `DOMAIN_SECURITY`.
  - `alert_fields` (object, required): Mapping of alert fields to fields in the XQL query results. Applies only when `action` is `ALERTS`. Otherwise, set to `null` or `{}`.
    - (any key: )
  - `alert_name` (string, required): Name of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
  - `alert_type` (string, enum: Unclassified, Ingestion, Collection, Parsing, Event_Forwarding, Correlation): Type of the generated alert. Applies only when `alert_domain` is `DOMAIN_HEALTH`, and replaces `alert_category` for that domain. Otherwise, set to `null`.
  - `crontab` (string, required): Schedule of the correlation rule, as a cron expression. Required when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `dataset` (string, required): Destination of the correlation rule results. Set to `alerts` to generate alerts, or to the name of a dataset or lookup dataset to write the results to. Can't be empty.
  - `description` (string, required): Correlation rule description.
  - `drilldown_query_timeframe` (string, required, enum: QUERY, ALERT): Time frame of the drilldown query. `QUERY` uses the time frame of the correlation rule query, and `ALERT` uses the time frame of the generated alert. Applies when `action` is `ALERTS`. `REAL_TIME` rules can't use `QUERY`.
  - `execution_mode` (string, required, enum: SCHEDULED, REAL_TIME): Correlation rule execution mode. Can't be empty. `REAL_TIME` rules must use `alerts` as the `dataset`, and must set `crontab`, `search_window`, and `timezone` to `null`.
  - `investigation_query_link` (string, required): XQL query to use for investigating the generated alerts.
  - `is_enabled` (boolean, required): Whether the correlation rule is enabled. Can't be empty.
  - `lookup_mapping` (array of object): Mapping of lookup dataset fields to fields in the XQL query results. Applies only when `action` is `LOOKUP_ADD` or `LOOKUP_DELETE`. Otherwise, omit it or set it to `null` or `[]`.
    - `db_type` (string, required, enum: string, numeric, float, datetime, boolean, dict, json): Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
    - `is_unique` (boolean): Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
    - `lookup_field` (string, required): Name of the field in the lookup dataset.
    - `mapped_val` (string, required): Name of the field in the XQL query results whose value is written to `lookup_field`.
  - `mapping_strategy` (string, required, enum: AUTO, CUSTOM): How the XQL query results are mapped to alert fields. `AUTO` maps them automatically, and `CUSTOM` uses the mapping in `alert_fields`. Defaults to `CUSTOM` when set to `null`.
  - `mitre_defs` (object, required): MITRE ATT&CK tactics and techniques associated with the correlation rule. Each key is a tactic, and each value is a list of techniques for that tactic. Write each tactic and technique as its ID followed by ` - ` and its name, for example `{"TA0005 - Defense Evasion": ["T1014 - Rootkit"]}`. Each value must be a list, which can be empty. Set to `null` or `{}` if no MITRE ATT&CK tactics apply.
    - (any key: )
  - `name` (string, required): Correlation rule name. Can't be empty.
  - `rule_id` (integer): ID of the correlation rule to update. Omit this field, or set it to `null`, to create a new correlation rule. If you specify an ID that doesn't exist on the tenant, the request fails for that rule.
  - `search_window` (string, required): Time range that each scheduled run of the rule queries, as a number followed by `minutes`, `hours`, or `days`. Minimum 10 minutes. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `severity` (string, required, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN, User Defined): Severity of the alerts that the correlation rule generates. Required when `action` is `ALERTS`. If you set `User Defined`, you must also set `user_defined_severity`.
  - `simple_schedule` (string, required): Correlation rule schedule, as shown in the UI.
  - `suppression_duration` (string, required): How long to suppress duplicate alerts, as a number followed by `minutes`, `hours`, or `days`. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
  - `suppression_enabled` (boolean, required): Whether alert suppression is enabled. Can't be empty.
  - `suppression_fields` (array of string, required): Fields whose values identify duplicate alerts for suppression. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
  - `timezone` (string, required): Time zone for the schedule, as an IANA time zone name. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `user_defined_category` (string, required): Field in the XQL query results that sets the alert category. Required when `alert_category` is `User Defined`. Otherwise, set to `null`.
  - `user_defined_severity` (string, required): Field in the XQL query results that sets the alert severity. Required when `severity` is `User Defined`. Otherwise, set to `null`.
  - `xql_query` (string, required): Correlation rule XQL query. Can't be empty.
Responses:
- 200: OK
  - `added_objects` (array of object): List of Correlation Rule objects added.
    - `id` (integer): ID of the created correlation rule.
    - `status` (string): Result message.
  - `errors` (array of object): Rules that failed, with the index of each rule in the request and the reason it failed.
    - `index` (integer): Index of the failed rule in `request_data`, starting at 0.
    - `status` (string): Reason the rule failed.
  - `updated_objects` (array of object): List of Correlation Rule objects updated.
    - `id` (integer): ID of the updated correlation rule.
    - `status` (string): Result message.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/correlations/insert` (post-public_api-v1-correlations-insert)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (array of object, required): List of correlation rules to create or update.
  - `action` (string, enum: ALERTS, DATASET, LOOKUP_ADD, LOOKUP_DELETE): Where the correlation rule sends its results: - `ALERTS`: Generate alerts. `dataset` must be `alerts`. - `DATASET`: Write the results to the dataset named in `dataset`. - `LOOKUP_ADD`: Add the results to the lookup dataset named in `dataset`. Requires `lookup_mapping`. - `LOOKUP_DELETE`: Delete matching rows from the lookup dataset named in `dataset`. Requires `lookup_mapping`. If you omit this field or set it to `null`, the action is `ALERTS` when `dataset` is `alerts`, and `DATASET` otherwise. To write to a lookup dataset, you must set `action` explicitly.
  - `alert_category` (string, required, enum: OTHER, PERSISTENCE, EVASION, TAMPERING, FILE_TYPE_OBFUSCATION, PRIVILEGE_ESCALATION, CREDENTIAL_ACCESS, LATERAL_MOVEMENT, EXECUTION, COLLECTION, EXFILTRATION, INFILTRATION, DROPPER, FILE_PRIVILEGE_MANIPULATION, RECONNAISSANCE, DISCOVERY, User Defined): Category of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. If you set `User Defined`, you must also set `user_defined_category`. Can't be used together with `alert_type`.
  - `alert_description` (string, required): Description of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
  - `alert_domain` (string): Domain of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. The built-in domains are `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, and `DOMAIN_IT`, and your tenant can include custom domains. Domains other than `DOMAIN_SECURITY` require a Cortex XSIAM license. If you omit this field or set it to `null` when `dataset` is `alerts`, the domain is `DOMAIN_SECURITY`.
  - `alert_fields` (object, required): Mapping of alert fields to fields in the XQL query results. Applies only when `action` is `ALERTS`. Otherwise, set to `null` or `{}`.
  - `alert_name` (string, required): Name of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
  - `alert_type` (string, enum: Unclassified, Ingestion, Collection, Parsing, Event_Forwarding, Correlation): Type of the generated alert. Applies only when `alert_domain` is `DOMAIN_HEALTH`, and replaces `alert_category` for that domain. Otherwise, set to `null`.
  - `crontab` (string, required): Schedule of the correlation rule, as a cron expression. Required when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `dataset` (string, required): Destination of the correlation rule results. Set to `alerts` to generate alerts, or to the name of a dataset or lookup dataset to write the results to. Can't be empty.
  - `description` (string, required): Correlation rule description.
  - `drilldown_query_timeframe` (string, required, enum: QUERY, ALERT): Time frame of the drilldown query. `QUERY` uses the time frame of the correlation rule query, and `ALERT` uses the time frame of the generated alert. Applies when `action` is `ALERTS`. `REAL_TIME` rules can't use `QUERY`.
  - `execution_mode` (string, required, enum: SCHEDULED, REAL_TIME): Correlation rule execution mode. Can't be empty. `REAL_TIME` rules must use `alerts` as the `dataset`, and must set `crontab`, `search_window`, and `timezone` to `null`.
  - `investigation_query_link` (string, required): XQL query to use for investigating the generated alerts.
  - `is_enabled` (boolean, required): Whether the correlation rule is enabled. Can't be empty.
  - `lookup_mapping` (array of object): Mapping of lookup dataset fields to fields in the XQL query results. Applies only when `action` is `LOOKUP_ADD` or `LOOKUP_DELETE`. Otherwise, omit it or set it to `null` or `[]`.
    - `db_type` (string, required, enum: string, numeric, float, datetime, boolean, dict, json): Data type of `lookup_field`. If it doesn't match the lookup dataset, the actual field type is used.
    - `is_unique` (boolean): Whether the field identifies a unique row. If any mapped field is unique, matching rows are updated instead of added. Defaults to `false`.
    - `lookup_field` (string, required): Name of the field in the lookup dataset.
    - `mapped_val` (string, required): Name of the field in the XQL query results whose value is written to `lookup_field`.
  - `mapping_strategy` (string, required, enum: AUTO, CUSTOM): How the XQL query results are mapped to alert fields. `AUTO` maps them automatically, and `CUSTOM` uses the mapping in `alert_fields`. Defaults to `CUSTOM` when set to `null`.
  - `mitre_defs` (object, required): MITRE ATT&CK tactics and techniques associated with the correlation rule. Each key is a tactic, and each value is a list of techniques for that tactic. Write each tactic and technique as its ID followed by ` - ` and its name, for example `{"TA0005 - Defense Evasion": ["T1014 - Rootkit"]}`. Each value must be a list, which can be empty. Set to `null` or `{}` if no MITRE ATT&CK tactics apply.
  - `name` (string, required): Correlation rule name. Can't be empty.
  - `rule_id` (integer): ID of the correlation rule to update. Omit this field, or set it to `null`, to create a new correlation rule. If you specify an ID that doesn't exist on the tenant, the request fails for that rule.
  - `search_window` (string, required): Time range that each scheduled run of the rule queries, as a number followed by `minutes`, `hours`, or `days`. Minimum 10 minutes. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `severity` (string, required, enum: SEV_010_INFO, SEV_020_LOW, SEV_030_MEDIUM, SEV_040_HIGH, SEV_050_CRITICAL, SEV_090_UNKNOWN, User Defined): Severity of the alerts that the correlation rule generates. Required when `action` is `ALERTS`. If you set `User Defined`, you must also set `user_defined_severity`.
  - `simple_schedule` (string, required): Correlation rule schedule, as shown in the UI.
  - `suppression_duration` (string, required): How long to suppress duplicate alerts, as a number followed by `minutes`, `hours`, or `days`. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
  - `suppression_enabled` (boolean, required): Whether alert suppression is enabled. Can't be empty.
  - `suppression_fields` (array of string, required): Fields whose values identify duplicate alerts for suppression. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
  - `timezone` (string, required): Time zone for the schedule, as an IANA time zone name. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
  - `user_defined_category` (string, required): Field in the XQL query results that sets the alert category. Required when `alert_category` is `User Defined`. Otherwise, set to `null`.
  - `user_defined_severity` (string, required): Field in the XQL query results that sets the alert severity. Required when `severity` is `User Defined`. Otherwise, set to `null`.
  - `xql_query` (string, required): Correlation rule XQL query. Can't be empty.
Responses:
- 200: OK
  - `added_objects` (array of object): List of Correlation Rule objects added.
    - `id` (integer): ID of the created correlation rule.
    - `status` (string): Result message.
  - `errors` (array of object): Rules that failed, with the index of each rule in the request and the reason it failed.
    - `index` (integer): Index of the failed rule in `request_data`, starting at 0.
    - `status` (string): Reason the rule failed.
  - `updated_objects` (array of object): List of Correlation Rule objects updated.
    - `id` (integer): ID of the updated correlation rule.
    - `status` (string): Result message.
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]

## Delete Correlation Rules

> Delete correlation rules selected by filter.\
> \
> You must specify at least one filter. Requests without filters are rejected.\
> \
> \*\*Note:\*\* This endpoint only applies to custom correlation rules, such as rules created in the UI or through the API. Correlation rules installed from content packs (Marketplace) are excluded and can't be deleted.\
> \
> Requires the granular RBAC permission for this feature.

Server: `https://api-yourfqdn`

Tag `Correlation Rules`

[only XSIAM]

**POST** `/public_api/v1/correlations/delete` (post-public_api-v1-correlations-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required)
  - `filters` (array of object, required, minItems 1): An array of filter fields.
    - `field` (string, enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only XDR CLOUD]

**POST** `/public_api/v1/correlations/delete` (post-public_api-v1-correlations-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required)
  - `filters` (array of object, required, minItems 1): An array of filter fields.
    - `field` (string, enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
      - oneOf:
        - (string)
        - (array of )
        - (boolean)
        - (integer)
      - (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/correlations/delete` (post-public_api-v1-correlations-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `request_data` (object, required)
  - `filters` (array of object, required, minItems 1): An array of filter fields.
    - `field` (string, enum: rule_id, name, severity, xql_query, is_enabled, description, alert_name, alert_category, alert_description, alert_fields, execution_mode, search_window, simple_schedule, timezone, crontab, suppression_enabled, suppression_duration, suppression_fields, dataset, user_defined_severity, user_defined_category, mitre_defs, investigation_query_link, drilldown_query_timeframe, mapping_strategy, alert_domain, alert_type, action): Identifies the correlation rule field the filter is matching. Filters are based on the following keywords: - `rule_id`: Correlation rule ID. - `name`: Correlation rule name. - `severity`: Correlation rule severity. - `xql_query`: Correlation rule XQL query. - `is_enabled`: Whether the correlation rule is enabled or disabled. - `description`: Correlation rule description. - `alert_name`: Alert name. - `alert_category`: Alert category. - `alert_description`: Alert description. - `alert_fields`: Alert fields. - `execution_mode`: Whether execution mode is scheduled or real time. - `search_window`: Amount of time for search window. - `simple_schedule`: Correlation rule schedule. - `timezone`: Correlation rule timezone. - `crontab`: Linux scheduling for correlation rule. - `suppression_enabled`: Whether suppression is enabled for correlation rule. - `suppression_duration`: Duration of correlation rule suppression. - `suppression_fields`: Suppression fields. - `dataset`: Correlation rule dataset. - `user_defined_severity`: User-defined severity. - `user_defined_category`: User-defined category. - `mitre_defs`: MITRE definitions. - `investigation_query_link`: Investigation query link. - `drilldown_query_timeframe`: Whether the drilldown query timeframe is query or alert. - `mapping_strategy`: Whether the mapping strategy is auto or custom. - `alert_domain`: Alert domain. - `alert_type`: Alert type. - `action`: Correlation rule action.
    - `operator` (string, enum: EQ, NEQ, IN, GTE, LTE): Identifies the comparison operator you want to use for this filter. Valid keywords are: `EQ` / `NEQ` - `rule_id`: Integer - `name`: String - `severity`: String - `xql_query`: String - `is_enabled`: Boolean - `description`: String - `alert_name`: String - `alert_category`: String - `alert_description`: String - `alert_fields`: String or dictionary - `execution_mode`: String - `search_window`: String - `simple_schedule`: String - `timezone`: String - `crontab`: String - `suppression_enabled`: Boolean - `suppression_duration`: String - `dataset`: String - `user_defined_severity`: String - `user_defined_category`: String - `investigation_query_link`: String - `drilldown_query_timeframe`: String - `mapping_strategy`: String - `alert_domain`: String - `alert_type`: String - `action`: String `IN` - `suppression_fields`: List of strings - `mitre_defs`: List of strings
    - `value` (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
      - oneOf:
        - (string)
        - (array)
        - (boolean)
      - (): Value that this filter must match. The contents of this field will differ depending on the correlation rule field that you specified for this filter: - `rule_id`: Integer, the correlation rule ID. - `name`, `xql_query`, `description`, `alert_name`, `alert_description`, `alert_fields`, `suppression_duration`, `dataset`, `user_defined_severity`, `user_defined_category`, `investigation_query_link`: String. - `severity`: String, can be one of the following: `SEV_010_INFO`, `SEV_020_LOW`, `SEV_030_MEDIUM`, `SEV_040_HIGH`, `SEV_050_CRITICAL`, `SEV_090_UNKNOWN`, `User Defined`. - `is_enabled`: Boolean: `true` or `false`. - `alert_category`: String, can be one of the following: `other`, `persistence`, `evasion`, `tampering`, `file_type_obfuscation`, `privilege_escalation`, `credential_access`, `lateral_movement`, `execution`, `collection`, `exfiltration`, `infiltration`, `dropper`, `file_privilege_manipulation`, `reconnaissance`, `discovery`. - `alert_fields`: Dictionary. - `execution_mode`: String, can be one of the following: `scheduled` or `real_time`. - `search_window`: String, for example: "2 hours". - `simple_schedule`: String, for example: "5 minutes". - `timezone`: String, for example: "Asia/Jerusalem". - `crontab`: String, for example: "*/10 * * * *". - `suppression_enabled`: Boolean: `true` or `false`. - `suppression_fields`: List of strings. - `mitre_defs`: List of strings or dictionary. - `drilldown_query_timeframe`: String, can be one of the following: `query` or `alert`. - `mapping_strategy`: String, can be one of the following: `auto` or `custom`. - `alert_domain`: String, for example: `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, `DOMAIN_IT`, or a custom domain name. - `alert_type`: String, can be one of the following: `Unclassified`, `Ingestion`, `Collection`, `Parsing`, `Event_Forwarding`, `Correlation`. - `action`: String, can be one of the following: `ALERTS`, `DATASET`, `LOOKUP_ADD`, `LOOKUP_DELETE`.
Responses:
- 200: OK
  - `objects` (array of integer)
  - `objects_count` (integer)
- 400: Bad Request. Got invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]
