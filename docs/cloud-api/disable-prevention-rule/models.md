# Models

Path: Cortex Cloud APIs > Disable Prevention Rule > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/disable-prevention-rule/models
API version: Cortex Cloud
## The GetDataRequest object

```yaml
components:
  schemas:
    GetDataRequest:
      type: object
      properties:
        search_from:
          type: integer
          default: 0
          description: Zero-based index of the first Disable Prevention rule to return. Used for pagination.
          minimum: 0
        search_to:
          type: integer
          minimum: 1
          default: 100
          description: Index number of Disable Prevention rules to return starting from `search_from`.
        sort:
          "$ref": "#/components/schemas/SortingRequest"
        filters:
          type: array
          items:
            "$ref": "#/components/schemas/FilterRequest"
    SortingRequest:
      type: object
      required:
      - field
      - keyword
      properties:
        field:
          type: string
          description: 'Rule attribute to apply the filter on. For example: `rule_id`, `status`, `modification_time`, `platform`).'
        keyword:
          type: string
          enum:
          - asc
          - desc
          description: Determines the sort order.
    FilterRequest:
      type: object
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          description: 'Rule attribute to apply the filter on. For example: `rule_id`, `status`, `modification_time`, `platform`).'
        operator:
          type: string
          description: Comparison operator used for filtering. For example, (`eq`, `neq`, `gte`, `lte`, `contains` or `not_contains`)
          default: eq
        value:
          type: object
          description: |
            The value to compare against the specified field. The expected data type and format depend on the field being filtered and the operator used.

            **Examples:**

            * If the `field` is `status`, the `value` can be `enabled` or `disabled`.
            * If the `field` is `modification_time`, the `value` should be a Unix timestamp in milliseconds (for example, **`1762870187000`**).
            * If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, or `linux`
```


## Parts

- [Part 2](models--02-the-sortingrequest-object.md)
- [Part 3](models--03-the-disablepreventioneditrulepapirequest-object.md)
