# Issues

Path: Cortex XSIAM APIs > Issues APIs > Issues
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/issues-apis/issues
Part: 6 of 7
## Retrieve issue exclusion rules based on filters

> This endpoint retrieves a list of issue exclusion rules that match the specified filter criteria. It supports filtering, sorting, and pagination.\
> \
> ### Supported filters\
> \
> | Field | Operator | Value |\
> | ----- | -------- | ----- |\
> | `name` | `in` | Array of strings |\
> | `name` | `contains` | A single string |\
> | `status` | `in` | Array of strings: `enabled`, `disabled` |\
> | `exclusion_id` | `in` | Array of integers |\
> | `modification_time` | `gte`, `lte` | Integer (epoch milliseconds) |\
> \
> You can sort by `name`, `status`, `exclusion_id`, or `modification_time`. By default, results are sorted by `exclusion_id` in descending order. The maximum page size is 100 results.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/issue/exclusion_rules/search/":
    post:
      summary: Retrieve issue exclusion rules based on filters
      description: |-
        This endpoint retrieves a list of issue exclusion rules that match the specified filter criteria. It supports filtering, sorting, and pagination.

        ### Supported filters

        | Field | Operator | Value |
        | ----- | -------- | ----- |
        | `name` | `in` | Array of strings |
        | `name` | `contains` | A single string |
        | `status` | `in` | Array of strings: `enabled`, `disabled` |
        | `exclusion_id` | `in` | Array of integers |
        | `modification_time` | `gte`, `lte` | Integer (epoch milliseconds) |

        You can sort by `name`, `status`, `exclusion_id`, or `modification_time`. By default, results are sorted by `exclusion_id` in descending order. The maximum page size is 100 results.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: searchIssueExclusionRules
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
      requestBody:
        description: Filter, sort, and pagination options for the exclusion rule search.
        required: true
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
                      description: List of filter conditions. All conditions must match. See the table above for the supported fields, operators, and values.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - name
                            - status
                            - exclusion_id
                            - modification_time
                            description: Field to filter on.
                          operator:
                            type: string
                            enum:
                            - in
                            - contains
                            - gte
                            - lte
                            description: Comparison operator. Use `in` with `name`, `status`, and `exclusion_id`, `contains` with `name`, and `gte` or `lte` with `modification_time`.
                          value:
                            description: Value to match. A string for `contains`, an array of strings for `in` with `name` or `status`, an array of integers for `in` with `exclusion_id`, or an integer (epoch milliseconds) for `gte` and `lte` with `modification_time`.
                            anyOf:
                            - type: string
                            - type: array
                              items:
                                type: string
                            - type: array
                              items:
                                type: integer
                            - type: integer
                        required:
                        - field
                        - operator
                        - value
                    search_from:
                      type: integer
                      minimum: 0
                      default: 0
                      description: Starting index for pagination.
                    search_to:
                      type: integer
                      minimum: 1
                      default: 100
                      description: Ending index for pagination. Must be greater than `search_from`. The maximum page size is 100 results.
                    sort:
                      type: object
                      description: Sort configuration. By default, results are sorted by `exclusion_id` in descending order.
                      required:
                      - field
                      properties:
                        field:
                          type: string
                          enum:
                          - name
                          - status
                          - exclusion_id
                          - modification_time
                          description: Field to sort by.
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          default: desc
                          description: Sort direction.
      responses:
        '200':
          description: Exclusion rules retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      total_count:
                        type: integer
                        description: Total number of exclusion rules that match the filters.
                      result_count:
                        type: integer
                        description: Number of exclusion rules returned in this response.
                      data:
                        type: array
                        description: List of matching exclusion rules.
                        items:
                          type: object
                          properties:
                            exclusion_id:
                              type: integer
                              description: ID of the exclusion rule.
                            name:
                              type: string
                              description: Name of the exclusion rule.
                            description:
                              type: string
                              description: Text description of the rule condition.
                            comment:
                              type: string
                              description: Comment on the exclusion rule.
                            status:
                              type: string
                              description: 'Status of the exclusion rule: `ENABLED` or `DISABLED`.'
                            backward_scan_status:
                              type: string
                              description: 'Status of the scan that applies the rule to existing issues: `PENDING`, `DONE`, `FAILED`, or `DISABLED`. Can be empty.'
                            user:
                              type: string
                              description: Full name of the user who last modified the rule.
                            user_mail:
                              type: string
                              description: Email address of the user who last modified the rule.
                            modification_time:
                              type: integer
                              description: Time the rule was last modified, in epoch milliseconds.
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '422':
          description: Unprocessable entity. The request body failed validation.
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Issues
components:
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Forbidden:
      description: Forbidden. The caller lacks the required permission or scope for this action.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

## Add an issue exclusion rule

> This endpoint creates an issue exclusion rule from a condition on issue fields. Set `apply_on_existing_issues` to `true` to also exclude the existing issues that match the condition.\
> \
> By default, a tenant can have up to 1,000 exclusion rules. The API returns a `400` error when this limit is reached, or when `apply_on_existing_issues` is `true` and more than 100,000 existing issues match the condition. The API returns a `403` error when your scope does not cover the rule, and a `422` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid `rule_condition`.\
> \
> Adding a rule with the same condition as an existing rule does not fail. A new rule is created.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/issue/exclusion_rules/add/":
    post:
      summary: Add an issue exclusion rule
      description: |-
        This endpoint creates an issue exclusion rule from a condition on issue fields. Set `apply_on_existing_issues` to `true` to also exclude the existing issues that match the condition.

        By default, a tenant can have up to 1,000 exclusion rules. The API returns a `400` error when this limit is reached, or when `apply_on_existing_issues` is `true` and more than 100,000 existing issues match the condition. The API returns a `403` error when your scope does not cover the rule, and a `422` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid `rule_condition`.

        Adding a rule with the same condition as an existing rule does not fail. A new rule is created.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: addIssueExclusionRule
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
      requestBody:
        description: Definition of the exclusion rule to create.
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  required:
                  - name
                  - rule_condition
                  properties:
                    name:
                      type: string
                      minLength: 1
                      maxLength: 600
                      description: Name of the exclusion rule. Cannot be blank.
                    comment:
                      type: string
                      default: ''
                      description: Comment on the exclusion rule.
                    rule_condition:
                      "$ref": "#/components/schemas/ExclusionRuleCondition"
                    status:
                      type: string
                      enum:
                      - enabled
                      - disabled
                      default: enabled
                      description: Status of the exclusion rule.
                    apply_on_existing_issues:
                      type: boolean
                      default: false
                      description: Whether to also exclude existing issues that match the rule. The request is rejected with a `400` error when more than 100,000 existing issues match.
      responses:
        '200':
          description: Exclusion rule created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      exclusion_id:
                        type: integer
                        description: ID of the new exclusion rule.
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '422':
          description: Unprocessable entity. A field in the request is invalid. For example, a required field is missing, a value has the wrong type, the request has an unknown field, or `rule_condition` is invalid.
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Issues
components:
  schemas:
    ExclusionRuleCondition:
      type: object
      description: |-
        Condition that defines which issues the rule excludes. Build it like a filter in the Issue Exclusions UI.

        **Structure**

        - The top level is an object with one key: `AND` or `OR`.
        - A single condition is an object with exactly three keys: `{"SEARCH_FIELD": <field>, "SEARCH_TYPE": <operator>, "SEARCH_VALUE": <value>}`.
        - `AND` takes a list of conditions and values groups. All of them must match.
        - A values group matches one field against several values. Use `{"OR": [...]}` with `eq` or `contains`, or `{"AND": [...]}` with `neq` or `not_contains`. It needs at least 2 conditions that use the same field and operator, with different values.
        - `OR` takes a list of at least 2 `AND` groups. The rule matches when any `AND` group matches.
        - No other nesting is supported.

        **Supported fields**

        Set `SEARCH_FIELD` to the field name shown in the Cortex UI. Names are not case-sensitive.

        | Field | Type |
        | ----- | ---- |
        | External Id | Text |
        | Name | Text |
        | Description | Text |
        | Detection Rule ID | Text |
        | Category | Text |
        | Resolution Comment | Text |
        | Assignee Email | Text |
        | Insert Time | Timestamp |
        | Issue Domain | Enum |
        | Detection Method | Enum |
        | Status | Enum |
        | Resolution Reason | Enum |
        | Severity | Enum |

        You can also use normalized issue fields, except JSON fields. A normalized field works only if its type is listed in the next table.

        **Operators by field type**

        | Type | `SEARCH_TYPE` | `SEARCH_VALUE` |
        | ---- | ------------- | -------------- |
        | Text | `eq`, `neq`, `contains`, `not_contains` | A string |
        | Enum | `eq`, `neq` | A display value, see below |
        | Boolean | `eq`, `neq` | `true` or `false` |
        | Number | `eq`, `gt`, `gte`, `lt`, `lte` | A number |
        | Timestamp | `range` | `{"from": <epoch ms>, "to": <epoch ms>}`. `from` cannot be later than `to`. |

        For a field that offers a fixed list of values in the Cortex UI, set `SEARCH_VALUE` to the value as the UI shows it, for example `High` for Severity. Values are not case-sensitive. If the value is not valid, the `422` error lists the allowed values.
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Forbidden:
      description: Forbidden. The caller lacks the required permission or scope for this action.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

