# Issues

Path: Cortex XSIAM APIs > Issues APIs > Issues
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/issues-apis/issues
Part: 7 of 7
## Edit an issue exclusion rule

> This endpoint updates an existing issue exclusion rule. Provide the ID of the rule in `exclusion_id` and the fields to change in `update_data`. At least one field is required. `apply_on_existing_issues` is required when you send `rule_condition`.\
> \
> The API returns a `400` error when `apply_on_existing_issues` is `true` and more than 100,000 existing issues match the condition. The API returns a `403` error when your scope does not cover the rule, a `404` error when the rule is not found, and a `422` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid `rule_condition`.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/issue/exclusion_rules/edit/":
    post:
      summary: Edit an issue exclusion rule
      description: |-
        This endpoint updates an existing issue exclusion rule. Provide the ID of the rule in `exclusion_id` and the fields to change in `update_data`. At least one field is required. `apply_on_existing_issues` is required when you send `rule_condition`.

        The API returns a `400` error when `apply_on_existing_issues` is `true` and more than 100,000 existing issues match the condition. The API returns a `403` error when your scope does not cover the rule, a `404` error when the rule is not found, and a `422` error when a field in the request is invalid, for example a missing required field, a value of the wrong type, an unknown field, or an invalid `rule_condition`.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: editIssueExclusionRule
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
        description: ID of the exclusion rule and the fields to update.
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
                  - exclusion_id
                  - update_data
                  properties:
                    exclusion_id:
                      type: integer
                      minimum: 1
                      description: ID of the exclusion rule to edit
                    update_data:
                      type: object
                      description: Fields to update. All properties are optional, but at least one is required.
                      properties:
                        name:
                          type: string
                          minLength: 1
                          maxLength: 600
                          description: New name of the exclusion rule. Cannot be blank.
                        comment:
                          type: string
                          description: New comment on the exclusion rule.
                        rule_condition:
                          "$ref": "#/components/schemas/ExclusionRuleCondition"
                        status:
                          type: string
                          enum:
                          - enabled
                          - disabled
                          description: New status of the exclusion rule.
                        apply_on_existing_issues:
                          type: boolean
                          description: Whether to apply the rule to existing issues. `true` starts a new scan that excludes existing issues that match the rule, using the new `rule_condition` if you send one or the current condition if you do not. `false` sets `backward_scan_status` to `DISABLED`. It does not stop a scan that has already started, and it does not restore issues that an earlier scan excluded. Excluded issues can be restored only in the Cortex console. If you leave this field out, `backward_scan_status` does not change. Required when `rule_condition` is provided. When `true`, the request is rejected with a `400` error if more than 100,000 existing issues match.
      responses:
        '200':
          description: Exclusion rule updated successfully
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
                        description: ID of the updated exclusion rule.
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. The exclusion rule does not exist.
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
        '422':
          description: Unprocessable entity. A field in the request is invalid. For example, a required field is missing, a value has the wrong type, the request has an unknown field, `update_data` is empty, or `rule_condition` is invalid.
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

## Delete an issue exclusion rule

> This endpoint deletes an issue exclusion rule.\
> \
> The API returns a `403` error when your scope does not cover the rule and a `404` error when the rule is not found.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/issue/exclusion_rules/delete/":
    post:
      summary: Delete an issue exclusion rule
      description: |-
        This endpoint deletes an issue exclusion rule.

        The API returns a `403` error when your scope does not cover the rule and a `404` error when the rule is not found.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: deleteIssueExclusionRule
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
        description: ID of the exclusion rule to delete.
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
                  - exclusion_id
                  properties:
                    exclusion_id:
                      type: integer
                      minimum: 1
                      description: ID of the exclusion rule to delete
      responses:
        '200':
          description: Exclusion rule deleted successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      deleted_exclusion_id:
                        type: integer
                        description: ID of the deleted exclusion rule.
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. The exclusion rule does not exist.
          content:
            application/json:
              schema:
                type: object
                properties:
                  error:
                    type: string
        '422':
          description: Unprocessable entity. The request data is invalid.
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
