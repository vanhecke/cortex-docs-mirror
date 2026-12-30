# Correlation Rules

Path: Cortex Cloud APIs > Cortex Platform > Correlation Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/correlation-rules
Part: 5 of 6
```yaml
paths:
  "/public_api/v1/correlations/insert":
    post:
      tags:
      - Correlation Rules
      summary: Insert or update Correlation Rules
      description: |-
        Insert new Correlation Rules or update existing Correlation Rules.

        **Note:** The correlation rule `rule_id` is tenant specific and can't be used across tenants. Inserting Correlation Rules with the same `rule_id` as an existing Correlation Rule on that tenant will overwrite the existing Correlation Rule.

        To create a new correlation rule, omit `rule_id`. If you specify a `rule_id` that doesn't exist on the tenant, the request fails for that rule.

        **Note:** This endpoint only applies to custom correlation rules, such as rules created in the UI or through the API. You can't create or update correlation rules installed from content packs (Marketplace).

        **Note:** Each correlation rule must include all required fields, even if you don't use them. For fields you don't use, send `null` or an empty value. The following required fields can't be empty: `name`, `xql_query`, `dataset`, `is_enabled`, `suppression_enabled`, and `execution_mode`. If a required field is missing, the request fails for that rule. The `action`, `alert_domain`, `alert_type`, `lookup_mapping`, and `rule_id` fields are optional.

        Some fields depend on the values of other fields. For example, `severity` is required when `action` is `ALERTS`, and `crontab` is required when `execution_mode` is `SCHEDULED`. Fields that don't apply to the rule must be `null` or empty. See the field descriptions for details.

        The request returns HTTP 200 if all rules succeed, 207 if some rules fail, and 400 if all rules fail. Each failed rule is listed in `errors` with its index in the request and the reason it failed.

        Requires the granular RBAC permission for this feature.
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
      operationId: post-public_api-v1-correlations-insert
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: array
                  items:
                    type: object
                    required:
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
                    properties:
                      rule_id:
                        type: integer
                        nullable: true
                        description: ID of the correlation rule to update. Omit this field, or set it to `null`, to create a new correlation rule. If you specify an ID that doesn't exist on the tenant, the request fails for that rule.
                      name:
                        type: string
                        description: Correlation rule name. Can't be empty.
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
                        description: Severity of the alerts that the correlation rule generates. Required when `action` is `ALERTS`. If you set `User Defined`, you must also set `user_defined_severity`.
                      xql_query:
                        type: string
                        description: Correlation rule XQL query. Can't be empty.
                      is_enabled:
                        type: boolean
                        description: Whether the correlation rule is enabled. Can't be empty.
                      description:
                        type: string
                        nullable: true
                        description: Correlation rule description.
                      action:
                        type: string
                        nullable: true
                        enum:
                        - ALERTS
                        - DATASET
                        - LOOKUP_ADD
                        - LOOKUP_DELETE
                        description: |-
                          Where the correlation rule sends its results:
                          - `ALERTS`: Generate alerts. `dataset` must be `alerts`.
                          - `DATASET`: Write the results to the dataset named in `dataset`.
                          - `LOOKUP_ADD`: Add the results to the lookup dataset named in `dataset`. Requires `lookup_mapping`.
                          - `LOOKUP_DELETE`: Delete matching rows from the lookup dataset named in `dataset`. Requires `lookup_mapping`.

                          If you omit this field or set it to `null`, the action is `ALERTS` when `dataset` is `alerts`, and `DATASET` otherwise. To write to a lookup dataset, you must set `action` explicitly.
                      dataset:
                        type: string
                        description: Destination of the correlation rule results. Set to `alerts` to generate alerts, or to the name of a dataset or lookup dataset to write the results to. Can't be empty.
                      alert_name:
                        type: string
                        nullable: true
                        description: Name of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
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
                        description: Category of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. If you set `User Defined`, you must also set `user_defined_category`. Can't be used together with `alert_type`.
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
                        description: Type of the generated alert. Applies only when `alert_domain` is `DOMAIN_HEALTH`, and replaces `alert_category` for that domain. Otherwise, set to `null`.
                      alert_description:
                        type: string
                        nullable: true
                        description: Description of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`.
                      alert_domain:
                        type: string
                        nullable: true
                        description: Domain of the generated alert. Applies only when `action` is `ALERTS`. Otherwise, set to `null`. The built-in domains are `DOMAIN_SECURITY`, `DOMAIN_HEALTH`, `DOMAIN_HUNTING`, and `DOMAIN_IT`, and your tenant can include custom domains. Domains other than `DOMAIN_SECURITY` require a Cortex XSIAM license. If you omit this field or set it to `null` when `dataset` is `alerts`, the domain is `DOMAIN_SECURITY`.
                      alert_fields:
                        type: object
                        nullable: true
                        additionalProperties: {}
                        description: Mapping of alert fields to fields in the XQL query results. Applies only when `action` is `ALERTS`. Otherwise, set to `null` or `{}`.
                      execution_mode:
                        type: string
                        enum:
                        - SCHEDULED
                        - REAL_TIME
                        description: Correlation rule execution mode. Can't be empty. `REAL_TIME` rules must use `alerts` as the `dataset`, and must set `crontab`, `search_window`, and `timezone` to `null`.
                      search_window:
                        type: string
                        nullable: true
                        description: Time range that each scheduled run of the rule queries, as a number followed by `minutes`, `hours`, or `days`. Minimum 10 minutes. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
                      simple_schedule:
                        type: string
                        nullable: true
                        description: Correlation rule schedule, as shown in the UI.
                      timezone:
                        type: string
                        nullable: true
                        description: Time zone for the schedule, as an IANA time zone name. Applies only when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
                      crontab:
                        type: string
                        nullable: true
                        description: Schedule of the correlation rule, as a cron expression. Required when `execution_mode` is `SCHEDULED`. Otherwise, set to `null`.
                      suppression_enabled:
                        type: boolean
                        description: Whether alert suppression is enabled. Can't be empty.
                      suppression_duration:
                        type: string
                        nullable: true
                        description: How long to suppress duplicate alerts, as a number followed by `minutes`, `hours`, or `days`. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
                      suppression_fields:
                        type: array
                        nullable: true
                        items:
                          type: string
                        description: Fields whose values identify duplicate alerts for suppression. Applies only when `suppression_enabled` is `true`. Otherwise, set to `null`.
                      user_defined_severity:
                        type: string
                        nullable: true
                        description: Field in the XQL query results that sets the alert severity. Required when `severity` is `User Defined`. Otherwise, set to `null`.
                      user_defined_category:
                        type: string
                        nullable: true
                        description: Field in the XQL query results that sets the alert category. Required when `alert_category` is `User Defined`. Otherwise, set to `null`.
                      mitre_defs:
                        type: object
                        nullable: true
                        additionalProperties: {}
                        description: 'MITRE ATT&CK tactics and techniques associated with the correlation rule. Each key is a tactic, and each value is a list of techniques for that tactic. Write each tactic and technique as its ID followed by ` - ` and its name, for example `{"TA0005 - Defense Evasion": ["T1014 - Rootkit"]}`. Each value must be a list, which can be empty. Set to `null` or `{}` if no MITRE ATT&CK tactics apply.'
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
                        description: Time frame of the drilldown query. `QUERY` uses the time frame of the correlation rule query, and `ALERT` uses the time frame of the generated alert. Applies when `action` is `ALERTS`. `REAL_TIME` rules can't use `QUERY`.
                      mapping_strategy:
                        type: string
                        nullable: true
                        enum:
                        - AUTO
                        - CUSTOM
                        description: How the XQL query results are mapped to alert fields. `AUTO` maps them automatically, and `CUSTOM` uses the mapping in `alert_fields`. Defaults to `CUSTOM` when set to `null`.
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
                        description: Mapping of lookup dataset fields to fields in the XQL query results. Applies only when `action` is `LOOKUP_ADD` or `LOOKUP_DELETE`. Otherwise, omit it or set it to `null` or `[]`.
                  description: List of correlation rules to create or update.
        required: false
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
                    description: List of Correlation Rule objects added.
                    items:
                      type: object
                      properties:
                        id:
                          type: integer
                          description: ID of the created correlation rule.
                        status:
                          type: string
                          description: Result message.
                  updated_objects:
                    type: array
                    description: List of Correlation Rule objects updated.
                    items:
                      type: object
                      properties:
                        id:
                          type: integer
                          description: ID of the updated correlation rule.
                        status:
                          type: string
                          description: Result message.
                  errors:
                    type: array
                    description: Rules that failed, with the index of each rule in the request and the reason it failed.
                    items:
                      type: object
                      properties:
                        index:
                          type: integer
                          description: Index of the failed rule in `request_data`, starting at 0.
                        status:
                          type: string
                          description: Reason the rule failed.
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
