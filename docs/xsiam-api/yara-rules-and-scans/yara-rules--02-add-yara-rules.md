# YARA Rules

Path: Cortex XSIAM APIs > YARA Rules and Scans > YARA Rules
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/yara-rules-and-scans/yara-rules
Summary: Add, list, and delete YARA custom detection rules.
Part: 2 of 3
## Add YARA rules

> Adds one or more YARA custom detection rules to your tenant.\
> \
> Submit each rule as raw YARA rule text in the `rule_content` field. Cortex compiles every rule\
> before it is stored. Rules that compile successfully are returned in `added_rules`, and rules that\
> fail to compile are returned in `dropped_rules`. A request can therefore succeed partially: the\
> rules that compile are saved even when other rules in the same request are dropped.\
> \
> Only compilation failures are handled this way. In the following cases, Cortex rejects the whole\
> request with a `400` error and saves none of the rules:\
> \
> * The request contains two or more rules with the same name.\
> * A rule name in the request already exists in your tenant.\
> * Saving the rules would take your tenant over 10,000 rules.\
> * Another import of YARA rules is already in progress. Wait a few seconds, and then retry.\
> * None of the rules in the request compile.\
> * The combined size of all rules in the request exceeds 500 KB.\
> \
> Rules added through this endpoint are stored with the origin `public_api`, which distinguishes\
> them from rules uploaded through the Cortex XSIAM console, which are stored with the origin `user_upload`.\
> \
> **Note:** > A single request accepts up to 1000 rules, with a combined size of up to 500 KB for all rules in\
> > the request. A tenant can store up to 10,000 rules in total.\

> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> **Required permission:** Detections > Rules > View/Edit

```yaml
security:
- api-key-header-x-xdr-auth-id: []
  api-key-header-authorization: []
components:
  securitySchemes:
    api-key-header-x-xdr-auth-id:
      type: apiKey
      name: x-xdr-auth-id
      in: header
      description: The API key ID.
    api-key-header-authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key.
  schemas:
    YaraInsertRulesRequest:
      type: object
      description: Request to add YARA custom detection rules.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The request payload envelope.
          required:
          - rules
          properties:
            rules:
              type: array
              description: The YARA rules to add. Provide at least 1 rule and no more than 1000 rules.
              minItems: 1
              maxItems: 1000
              items:
                type: object
                required:
                - rule_content
                properties:
                  rule_content:
                    type: string
                    minLength: 1
                    description: The raw text content of a YARA rule. The rule must compile successfully to be stored.
    YaraInsertRulesResponse:
      type: object
      description: The outcome of an add rules request.
      properties:
        reply:
          type: object
          properties:
            added_rules:
              type: array
              description: The names of the rules that were added successfully.
              items:
                type: string
            dropped_rules:
              type: array
              description: The names of the rules that were dropped because they failed to compile. These rules were not saved.
              items:
                type: string
    ErrorResponse:
      type: object
      description: Standard error response returned when a request fails.
      properties:
        reply:
          type: object
          description: Error details container.
          properties:
            err_code:
              type: integer
              description: Numeric error code identifying the type of error.
            err_msg:
              type: string
              description: Human-readable error message describing what went wrong.
            err_extra:
              type: string
              description: Additional context about the error, if available.
  responses:
    BadRequest:
      description: Bad request. The request was malformed or contained invalid parameters.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Unauthorized:
      description: Unauthorized. Authentication credentials are missing or invalid.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    PaymentRequired:
      description: |
        Payment required. Your tenant does not have the required license, or the YARA rules and scans
        feature is not enabled.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Forbidden. The API key does not have the required permissions.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/yara/insert/":
    post:
      tags:
      - YARA Rules
      summary: Add YARA rules
      operationId: insertYaraRules
      description: |
        Adds one or more YARA custom detection rules to your tenant.

        Submit each rule as raw YARA rule text in the `rule_content` field. Cortex compiles every rule
        before it is stored. Rules that compile successfully are returned in `added_rules`, and rules that
        fail to compile are returned in `dropped_rules`. A request can therefore succeed partially: the
        rules that compile are saved even when other rules in the same request are dropped.

        Only compilation failures are handled this way. In the following cases, Cortex rejects the whole
        request with a `400` error and saves none of the rules:

        * The request contains two or more rules with the same name.
        * A rule name in the request already exists in your tenant.
        * Saving the rules would take your tenant over 10,000 rules.
        * Another import of YARA rules is already in progress. Wait a few seconds, and then retry.
        * None of the rules in the request compile.
        * The combined size of all rules in the request exceeds 500 KB.

        Rules added through this endpoint are stored with the origin `public_api`, which distinguishes
        them from rules uploaded through the Cortex XSIAM console, which are stored with the origin `user_upload`.

        {% hint style="info" %}
        A single request accepts up to 1000 rules, with a combined size of up to 500 KB for all rules in
        the request. A tenant can store up to 10,000 rules in total.
        {% endhint %}

        Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.

        **Required permission:** Detections > Rules > View/Edit
      requestBody:
        required: true
        description: The YARA rules to add.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/YaraInsertRulesRequest"
      responses:
        '200':
          description: |
            The request was processed. Review `added_rules` and `dropped_rules` to confirm the outcome for
            each rule. Rules in `dropped_rules` failed to compile and were not saved.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/YaraInsertRulesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '402':
          "$ref": "#/components/responses/PaymentRequired"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Get YARA rules

> Returns the YARA custom detection rules stored in your tenant, with optional filtering, sorting,\
> and pagination.\
> \
> The response includes the rule ID that you pass to the Start a YARA scan and Delete YARA rules\
> endpoints. Use `total_count` to see how many rules exist in the tenant and `filter_count` to see\
> how many match your filters before pagination is applied.\
> \
> For the fields you can filter and sort on, and the operators each field supports, see\
> Additional References.\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> **Required permission:** Detections > Rules > View

```yaml
security:
- api-key-header-x-xdr-auth-id: []
  api-key-header-authorization: []
components:
  securitySchemes:
    api-key-header-x-xdr-auth-id:
      type: apiKey
      name: x-xdr-auth-id
      in: header
      description: The API key ID.
    api-key-header-authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key.
  schemas:
    YaraGetRulesRequest:
      type: object
      description: Request to retrieve YARA custom detection rules.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The filtering, sorting, and pagination options.
          properties:
            filters:
              type: array
              description: |
                The filter criteria to apply. All filters are combined with a logical AND. For the
                supported fields and operators, see Additional References.
              items:
                "$ref": "#/components/schemas/YaraRuleFilter"
            sort:
              "$ref": "#/components/schemas/YaraRuleSort"
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: The zero-based index of the first result to return.
            search_to:
              type: integer
              minimum: 1
              default: 100
              description: |
                The index of the last result to return. `search_to` must be greater than `search_from`,
                and the resulting page size cannot exceed 100.
    YaraRuleFilter:
      type: object
      description: A single filter criterion.
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          description: The field to filter by.
          enum:
          - id
          - name
          - origin
          - description
          - author
          - created_by
          - first_seen
        operator:
          type: string
          description: |
            The comparison operator to apply. The operators available depend on the field. For the full
            mapping, see Additional References.
          enum:
          - eq
          - neq
          - contains
          - not_contains
          - gte
          - lte
        value:
          description: |
            The value to compare the field against. Use a string for text fields and a Unix epoch
            timestamp in milliseconds for `first_seen`.
          oneOf:
          - type: string
          - type: integer
    YaraRuleSort:
      type: object
      description: The sorting preference for the results.
      required:
      - field
      - keyword
      properties:
        field:
          type: string
          description: The field to sort by. Only `name`, `origin`, `author`, `created_by`, and `first_seen` are sortable.
          enum:
          - name
          - origin
          - author
          - created_by
          - first_seen
        keyword:
          type: string
          description: The sort direction.
          enum:
          - asc
          - desc
    YaraGetRulesResponse:
      type: object
      description: The YARA rules that match the query.
      properties:
        reply:
          type: object
          properties:
            data:
              type: array
              description: The rules matching the query, after pagination is applied.
              items:
                "$ref": "#/components/schemas/YaraRule"
            filter_count:
              type: integer
              minimum: 0
              description: The number of rules matching the filters, before pagination is applied.
            total_count:
              type: integer
              minimum: 0
              description: The total number of rules stored in the tenant.
    YaraRule:
      type: object
      description: A YARA custom detection rule.
      properties:
        id:
          type: string
          description: The unique identifier of the rule. Use this value to start a scan or delete the rule.
        name:
          type: string
          description: The name of the rule, taken from the rule definition.
        origin:
          type: string
          description: |
            The source the rule came from. `public_api` indicates the rule was added through this API,
            and `user_upload` indicates it was uploaded through the Cortex XSIAM console. When filtering on this
            field, use these values, for example `origin` `eq` `public_api`.
          enum:
          - public_api
          - user_upload
        first_seen:
          type: integer
          format: int64
          nullable: true
          description: The time the rule was created, as a Unix epoch timestamp in milliseconds.
        description:
          type: string
          nullable: true
          description: The description of the rule, taken from the `description` metadata field in the rule definition.
        author:
          type: string
          nullable: true
          description: The author of the rule, taken from the `author` metadata field in the rule definition.
        created_by:
          type: string
          description: The display name of the user who created the rule.
        rule_content:
          type: string
          description: The raw text content of the YARA rule.
    ErrorResponse:
      type: object
      description: Standard error response returned when a request fails.
      properties:
        reply:
          type: object
          description: Error details container.
          properties:
            err_code:
              type: integer
              description: Numeric error code identifying the type of error.
            err_msg:
              type: string
              description: Human-readable error message describing what went wrong.
            err_extra:
              type: string
              description: Additional context about the error, if available.
  responses:
    BadRequest:
      description: Bad request. The request was malformed or contained invalid parameters.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Unauthorized:
      description: Unauthorized. Authentication credentials are missing or invalid.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    PaymentRequired:
      description: |
        Payment required. Your tenant does not have the required license, or the YARA rules and scans
        feature is not enabled.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Forbidden. The API key does not have the required permissions.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/yara/get/":
    post:
      tags:
      - YARA Rules
      summary: Get YARA rules
      operationId: getYaraRules
      description: |
        Returns the YARA custom detection rules stored in your tenant, with optional filtering, sorting,
        and pagination.

        The response includes the rule ID that you pass to the Start a YARA scan and Delete YARA rules
        endpoints. Use `total_count` to see how many rules exist in the tenant and `filter_count` to see
        how many match your filters before pagination is applied.

        For the fields you can filter and sort on, and the operators each field supports, see
        [Additional References](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/yara-rules-and-scans/yara-papi-tables).

        Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.

        **Required permission:** Detections > Rules > View
      requestBody:
        required: true
        description: The filtering, sorting, and pagination options.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/YaraGetRulesRequest"
      responses:
        '200':
          description: Successful response containing the rules that match the query.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/YaraGetRulesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '402':
          "$ref": "#/components/responses/PaymentRequired"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

