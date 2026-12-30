# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 2 of 11
## The violation object

```yaml
components:
  schemas:
    violation:
      type: object
      title: violation
      properties:
        hostname:
          type: string
        username:
          type: string
        ip:
          type: string
        timestamp:
          type: integer
        violation_id:
          type: integer
        type:
          type: string
        vendor_id:
          type: string
        vendor:
          type: string
        product_id:
          type: string
        product:
          type: string
        serial:
          type: string
        endpoint_id:
          type: string
```

## The GetAttackSurfaceRulesRequest object

```yaml
components:
  schemas:
    GetAttackSurfaceRulesRequest:
      type: object
      properties:
        request_data:
          "$ref": "#/components/schemas/GetAttackSurfaceRulesRequestData"
      required:
      - request_data
    GetAttackSurfaceRulesRequestData:
      type: object
      description: "(Required) A dictionary containing the API request fields.<br />An empty dictionary returns all results."
      properties:
        filters:
          type: array
          description: |
            Provides an array of filtered fields. Each JSON object can contain the following keywords:
              - field
              - operators
              - value
          items:
            "$ref": "#/components/schemas/AttackSurfaceRulesFilter"
        search_from:
          type: integer
          description: An integer representing the starting offset within the query result set from which you want attack surface rules returned
          minimum: 0
          default: 0
        search_to:
          type: integer
          description: An integer representing the end offset within the result set after which you do not want attack surface rules returned. <br />Attack surface rules in the alerts list that are indexed higher than this value are not returned in the final results set.
          minimum: 0
          default: 500
        sort:
          "$ref": "#/components/schemas/GetAttackSurfaceRulesSort"
    AttackSurfaceRulesFilter:
      type: object
      properties:
        field:
          type: string
          enum:
          - attack_surface_rule_id
          - category
          - priority
          - enabled_status
          - asm_alert_categories
          description: |
            Identifies the alert field the filter is matching. Filters are based on the following keywords:
              - enabled_status
              - category
              - priority
              - attack_surface_rule_id
              - asm_alert_categories
        operator:
          type: string
          enum:
          - in
          description: "String that identifies the comparison operator you want to use for this filter. \n  - in\n"
        value:
          description: Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
          oneOf:
          - type: string
          - type: array
            items:
              type: string
    GetAttackSurfaceRulesSort:
      type: object
      description: Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
      properties:
        field:
          type: string
          enum:
          - enabled_status
          - priority
          - category
          - attack_surface_rule_id
          - attack_surface_rule_name
          - created
          default: created
        keyword:
          type: string
          enum:
          - ASC
          - asc
          - DESC
          - desc
          description: Can either be ASC (ascending order) or DESC (descending order).
          default: desc
```

## The GetAttackSurfaceRulesRequestData object

```yaml
components:
  schemas:
    GetAttackSurfaceRulesRequestData:
      type: object
      description: "(Required) A dictionary containing the API request fields.<br />An empty dictionary returns all results."
      properties:
        filters:
          type: array
          description: |
            Provides an array of filtered fields. Each JSON object can contain the following keywords:
              - field
              - operators
              - value
          items:
            "$ref": "#/components/schemas/AttackSurfaceRulesFilter"
        search_from:
          type: integer
          description: An integer representing the starting offset within the query result set from which you want attack surface rules returned
          minimum: 0
          default: 0
        search_to:
          type: integer
          description: An integer representing the end offset within the result set after which you do not want attack surface rules returned. <br />Attack surface rules in the alerts list that are indexed higher than this value are not returned in the final results set.
          minimum: 0
          default: 500
        sort:
          "$ref": "#/components/schemas/GetAttackSurfaceRulesSort"
    AttackSurfaceRulesFilter:
      type: object
      properties:
        field:
          type: string
          enum:
          - attack_surface_rule_id
          - category
          - priority
          - enabled_status
          - asm_alert_categories
          description: |
            Identifies the alert field the filter is matching. Filters are based on the following keywords:
              - enabled_status
              - category
              - priority
              - attack_surface_rule_id
              - asm_alert_categories
        operator:
          type: string
          enum:
          - in
          description: "String that identifies the comparison operator you want to use for this filter. \n  - in\n"
        value:
          description: Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
          oneOf:
          - type: string
          - type: array
            items:
              type: string
    GetAttackSurfaceRulesSort:
      type: object
      description: Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
      properties:
        field:
          type: string
          enum:
          - enabled_status
          - priority
          - category
          - attack_surface_rule_id
          - attack_surface_rule_name
          - created
          default: created
        keyword:
          type: string
          enum:
          - ASC
          - asc
          - DESC
          - desc
          description: Can either be ASC (ascending order) or DESC (descending order).
          default: desc
```

## The AttackSurfaceRulesFilter object

```yaml
components:
  schemas:
    AttackSurfaceRulesFilter:
      type: object
      properties:
        field:
          type: string
          enum:
          - attack_surface_rule_id
          - category
          - priority
          - enabled_status
          - asm_alert_categories
          description: |
            Identifies the alert field the filter is matching. Filters are based on the following keywords:
              - enabled_status
              - category
              - priority
              - attack_surface_rule_id
              - asm_alert_categories
        operator:
          type: string
          enum:
          - in
          description: "String that identifies the comparison operator you want to use for this filter. \n  - in\n"
        value:
          description: Value that this filter must match. The contents of this field will differ depending on the alert field that you specified for this filter
          oneOf:
          - type: string
          - type: array
            items:
              type: string
```

## The GetAttackSurfaceRulesSort object

```yaml
components:
  schemas:
    GetAttackSurfaceRulesSort:
      type: object
      description: Identifies the sort order for the result set. By default, the sort is defined as created, DESC.
      properties:
        field:
          type: string
          enum:
          - enabled_status
          - priority
          - category
          - attack_surface_rule_id
          - attack_surface_rule_name
          - created
          default: created
        keyword:
          type: string
          enum:
          - ASC
          - asc
          - DESC
          - desc
          description: Can either be ASC (ascending order) or DESC (descending order).
          default: desc
```

## The GetAttackSurfaceRulesResponse object

```yaml
components:
  schemas:
    GetAttackSurfaceRulesResponse:
      type: object
      properties:
        reply:
          "$ref": "#/components/schemas/AttackSurfaceRulesPage"
      required:
      - reply
    AttackSurfaceRulesPage:
      type: object
      properties:
        total_count:
          type: integer
          minimum: 0
        result_count:
          type: integer
          minimum: 0
        attack_surface_rules:
          type: array
          items:
            "$ref": "#/components/schemas/AttackSurfaceRule"
      required:
      - total_count
      - result_count
      - attack_surface_rules
    AttackSurfaceRule:
      type: object
      properties:
        attack_surface_rule_name:
          type: string
        enabled_status:
          type: string
        priority:
          type: string
        description:
          type: string
        attack_surface_rule_id:
          type: string
        category:
          type: string
        knowledge_base_link:
          type: string
        created:
          type: integer
        modified:
          type: integer
        modified_by:
          type: string
        remediation_guidance:
          type: string
        asm_alert_categories:
          type: array
          items:
            type: string
      required:
      - attack_surface_rule_name
      - enabled_status
      - priority
      - description
      - attack_surface_rule_id
      - category
      - created
      - modified
      - remediation_guidance
      - asm_alert_categories
```

## The AttackSurfaceRulesPage object

```yaml
components:
  schemas:
    AttackSurfaceRulesPage:
      type: object
      properties:
        total_count:
          type: integer
          minimum: 0
        result_count:
          type: integer
          minimum: 0
        attack_surface_rules:
          type: array
          items:
            "$ref": "#/components/schemas/AttackSurfaceRule"
      required:
      - total_count
      - result_count
      - attack_surface_rules
    AttackSurfaceRule:
      type: object
      properties:
        attack_surface_rule_name:
          type: string
        enabled_status:
          type: string
        priority:
          type: string
        description:
          type: string
        attack_surface_rule_id:
          type: string
        category:
          type: string
        knowledge_base_link:
          type: string
        created:
          type: integer
        modified:
          type: integer
        modified_by:
          type: string
        remediation_guidance:
          type: string
        asm_alert_categories:
          type: array
          items:
            type: string
      required:
      - attack_surface_rule_name
      - enabled_status
      - priority
      - description
      - attack_surface_rule_id
      - category
      - created
      - modified
      - remediation_guidance
      - asm_alert_categories
```

## The AttackSurfaceRule object

```yaml
components:
  schemas:
    AttackSurfaceRule:
      type: object
      properties:
        attack_surface_rule_name:
          type: string
        enabled_status:
          type: string
        priority:
          type: string
        description:
          type: string
        attack_surface_rule_id:
          type: string
        category:
          type: string
        knowledge_base_link:
          type: string
        created:
          type: integer
        modified:
          type: integer
        modified_by:
          type: string
        remediation_guidance:
          type: string
        asm_alert_categories:
          type: array
          items:
            type: string
      required:
      - attack_surface_rule_name
      - enabled_status
      - priority
      - description
      - attack_surface_rule_id
      - category
      - created
      - modified
      - remediation_guidance
      - asm_alert_categories
```

## The DefaultApiErrorResponse object

```yaml
components:
  schemas:
    DefaultApiErrorResponse:
      type: object
      properties:
        reply:
          description: The query results upon error.
          allOf:
          - "$ref": "#/components/schemas/GenericReply"
      required:
      - reply
    GenericReply:
      type: object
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

## The GenericReply object

```yaml
components:
  schemas:
    GenericReply:
      type: object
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

## The Error object

```yaml
components:
  schemas:
    Error:
      type: object
      properties:
        code:
          type: integer
          description: Error code
        status:
          type: string
          description: Error name
        message:
          type: string
          description: Error message
        errors:
          type: object
          description: Errors
```

## The VersionObj object

```yaml
components:
  schemas:
    VersionObj:
      title: VersionObj
      type: object
      required:
      - version
      properties:
        version:
          type: string
          description: Cortex CLI version
```

