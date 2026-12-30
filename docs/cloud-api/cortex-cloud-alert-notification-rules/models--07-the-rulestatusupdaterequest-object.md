# Models

Path: Cortex Cloud APIs > Cortex Cloud Alert Notification Rules > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-cloud-alert-notification-rules/models
Part: 7 of 7
## The RuleStatusUpdateRequest object

```yaml
components:
  schemas:
    RuleStatusUpdateRequest:
      type: object
      description: Enumerates the parameters required for updating the status of a rule
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - status
          properties:
            status:
              type: string
              enum:
              - enable
              - disable
              description: The new status of the rule.
      additionalProperties: false
```

## The SecurityHubForwardSource object

````yaml
components:
  schemas:
    SecurityHubForwardSource:
      title: SecurityHubForwardSource
      type: object
      description: An inline alternative to listing the AWS Security Hub application ID in ```applications```. Supported only with the ```alert``` forward type. Rules returned by the API list attached Security Hub applications in ```applications```, not in ```forward_source```.
      properties:
        application_id:
          type: string
          description: The ID of an existing ```aws_security_hub``` external application in the ```connected``` state.
        security_hub_format:
          type: string
          enum:
          - ASFF
          default: ASFF
          description: The finding format. AWS Security Finding Format (```ASFF```) is the only supported value. The value is case-insensitive and is stored as ```ASFF```; any other value is rejected. If omitted, defaults to ```ASFF```.
      required:
      - application_id
````

## The LogForwardType object

````yaml
components:
  schemas:
    LogForwardType:
      type: string
      description: 'The chosen log forwarding type  - Possible values: alert (Refers to ```Issues```  log type on the UI. It can be used with email, Slack, Syslog, AWS S3, AWS SQS, AWS Security Hub, Splunk, and webhook), audit (Refers to ```Management Audit Logs``` log type on the UI. It can be used with email and Syslog), agent_audit (Refers to ```Agent Audit Logs``` log type on the UI. It can be used with email and Syslog), and case (Refers to ```Cases``` log type on the UI. It can be used with email, Slack, AWS S3, AWS SQS, Splunk, and webhook).'
      enum:
      - alert
      - audit
      - agent_audit
      - case
````

## The FilterCondition object

```yaml
components:
  schemas:
    FilterCondition:
      type: object
      description: A single filter condition that compares a field to a value using an operator.
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - REGEX_MATCH
          - REGEX_NOT_MATCH
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` will be used to evaluate the `SEARCH_FIELD`.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` will be compared to, based on the `SEARCH_TYPE` operator.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
```

## The FilterGroup object

````yaml
components:
  schemas:
    FilterGroup:
      type: object
      description: 'A logical group of filter items. Specify exactly one key: ```AND``` (all items must match) or ```OR``` (at least one item must match). Each item is either a ```FilterCondition``` or another nested ```FilterGroup```.'
      properties:
        AND:
          type: array
          description: Items that must all match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
        OR:
          type: array
          description: Items of which at least one must match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
      minProperties: 1
      maxProperties: 1
    FilterCondition:
      type: object
      description: A single filter condition that compares a field to a value using an operator.
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - REGEX_MATCH
          - REGEX_NOT_MATCH
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` will be used to evaluate the `SEARCH_FIELD`.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` will be compared to, based on the `SEARCH_TYPE` operator.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
````

## The BaseFilterExample object

````yaml
components:
  schemas:
    BaseFilterExample:
      type: object
      description: Base filter object for log forwarding rules with nested logical conditions. The SEARCH_FIELD and SEARCH_VALUE parameters are in essence open-ended and context-dependent. The field names vary by data source, module, and UI context. The field values depend on the specific field type and business logic. Please refer to the Create/Edit Notification Rule page on the UI for the latest availability of options for these fields. This filter is constructed as a logical requirement that limits data to a specific subset. It begins with the "filter" object, which acts as the container for the entire rule. Inside, it uses an "AND" logic gate, represented as a list (the square brackets []). This structure is designed to hold one or multiple conditions that must all be true at the same time for a result to be shown.
      properties:
        filter:
          "$ref": "#/components/schemas/FilterGroup"
      required:
      - filter
    FilterGroup:
      type: object
      description: 'A logical group of filter items. Specify exactly one key: ```AND``` (all items must match) or ```OR``` (at least one item must match). Each item is either a ```FilterCondition``` or another nested ```FilterGroup```.'
      properties:
        AND:
          type: array
          description: Items that must all match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
        OR:
          type: array
          description: Items of which at least one must match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
      minProperties: 1
      maxProperties: 1
    FilterCondition:
      type: object
      description: A single filter condition that compares a field to a value using an operator.
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - REGEX_MATCH
          - REGEX_NOT_MATCH
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` will be used to evaluate the `SEARCH_FIELD`.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` will be compared to, based on the `SEARCH_TYPE` operator.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
````

## The ComplexFilterExample object

````yaml
components:
  schemas:
    ComplexFilterExample:
      type: object
      description: 'Complex filter object for log forwarding rules with nested logical conditions. It is best to view each set of inner brackets as nested logical statements. This filter operates as a broad "OR" gate that allows a record to pass if it satisfies any one of three distinct logical paths. The first path is a straightforward check for records where the whitelist status is set to false, while the second path independently looks for records where the alert name field is empty. The third path is a complex, multi-layered requirement that only triggers if a record simultaneously meets several specific criteria: it must have a status of "Under Investigation," it must contain a valid device hash, and it must belong to a domain that is neither IT, Hunting, nor Health. By nesting these "AND" conditions within a primary "OR" structure, the filter is constructed to capture a wide net of general alerts while applying a highly specific set of exclusions for investigative data. The SEARCH_FIELD and SEARCH_VALUE parameters are in essence open-ended and context-dependent. The field names vary by data source, module, and UI context. The field values depend on the specific field type and business logic. Please refer to the Create/Edit Notification Rule page on the UI for the latest availability of options for these fields.'
      properties:
        filter:
          "$ref": "#/components/schemas/FilterGroup"
      required:
      - filter
    FilterGroup:
      type: object
      description: 'A logical group of filter items. Specify exactly one key: ```AND``` (all items must match) or ```OR``` (at least one item must match). Each item is either a ```FilterCondition``` or another nested ```FilterGroup```.'
      properties:
        AND:
          type: array
          description: Items that must all match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
        OR:
          type: array
          description: Items of which at least one must match.
          minItems: 1
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterCondition"
            - "$ref": "#/components/schemas/FilterGroup"
      minProperties: 1
      maxProperties: 1
    FilterCondition:
      type: object
      description: A single filter condition that compares a field to a value using an operator.
      properties:
        SEARCH_FIELD:
          type: string
          description: The field you want to filter.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - REGEX_MATCH
          - REGEX_NOT_MATCH
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` will be used to evaluate the `SEARCH_FIELD`.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` will be compared to, based on the `SEARCH_TYPE` operator.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
````

## The Metadata object

````yaml
components:
  schemas:
    Metadata:
      type: object
      description: Metadata for the response
      properties:
        total_count:
          type: integer
          description: The total number of notification rules returned in ```data```.
      required:
      - total_count
````
