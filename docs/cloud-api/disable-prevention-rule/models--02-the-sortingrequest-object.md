# Models

Path: Cortex Cloud APIs > Disable Prevention Rule > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/disable-prevention-rule/models
Part: 2 of 3
## The SortingRequest object

```yaml
components:
  schemas:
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
```

## The FilterRequest object

```yaml
components:
  schemas:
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

## The PublicGetDataResponse object

```yaml
components:
  schemas:
    PublicGetDataResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            data:
              type: array
              items:
                "$ref": "#/components/schemas/DisablePreventionRulePAPIObject"
            filter_count:
              type: integer
              description: The number of rules returned in the current response after applying filters.
            total_count:
              type: integer
              description: The total number of rules available that match the filter criteria, regardless of pagination.
    DisablePreventionRulePAPIObject:
      type: object
      properties:
        rule_id:
          type: string
          description: The unique identifier of the Disable Prevention rule.
        rule_name:
          type: string
          description: Name of the Disable Prevention rule.
        description:
          type: string
          description: Description explaining the purpose and behavior of the rule.
        platform:
          type: string
          description: Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
        conditions:
          type: object
          description: A combination of parameters configured during rule creation.
          properties:
            hash:
              type: string
              description: SHA256 hash
            path:
              type: string
              description: Path to the required files or folders
            signer:
              type: string
              description: Trusted signer
            command:
              type: string
              description: Command line argument
            sign_thumbprint:
              type: string
              description: Certificate thumbprint
        module_ids:
          type: array
          description: A list of module ids associated with the rule.
          items:
            type: integer
        profile_ids:
          type: array
          description: A list of profile ids to which the rule is applied.
          items:
            type: integer
        scope:
          type: string
          description: Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
        status:
          type: string
          description: Current state of the rule (for example, `enabled` or `disabled`).
        created_by:
          type: string
          description: Name of the user who created the rule.
        user_email:
          type: string
          description: Email address of the user associated with the creation or last modification of the rule.
        modification_time:
          type: integer
          format: int64
          description: Timestamp when the rule was last modified.
        associated_targets:
          type: array
          items:
            type: string
        suppress_issue:
          "$ref": "#/components/schemas/SuppressIssue"
    SuppressIssue:
      type: boolean
      default: false
      description: |-
        Whether to suppress issue generation for activity that matches the disable prevention rule.
        - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later.
        - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
```

## The BaseResponseString object

```yaml
components:
  schemas:
    BaseResponseString:
      type: object
      properties:
        reply:
          type: string
          description: Returns the Disable Prevention Rule ID.
```

## The DeleteResponseString object

```yaml
components:
  schemas:
    DeleteResponseString:
      type: object
      properties:
        reply:
          type: string
          description: Describes the result of the API operation.
```

## The BaseResponseArrayModules object

```yaml
components:
  schemas:
    BaseResponseArrayModules:
      type: object
      properties:
        reply:
          type: array
          items:
            "$ref": "#/components/schemas/DisablePreventionModulePAPIObject"
    DisablePreventionModulePAPIObject:
      type: object
      properties:
        module_id:
          type: integer
          description: Module ID associated with the rule.
        name:
          type: string
          description: Name of the security module.
        description:
          type: string
          description: Description of the disable prevention rule.
        profile_type:
          type: string
          description: Type of security profile.
        conditions_definition:
          type: object
          description: A combination of parameters configured during rule creation.
          properties:
            properties:
              type: object
              properties:
                hash:
                  type: object
                  description: SHA256 hash
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                path:
                  type: object
                  description: Path to the required files or folders
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                command:
                  type: object
                  description: Command line argument
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                signer:
                  type: object
                  description: Trusted signer
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                sign_thumbprint:
                  type: object
                  description: Certificate thumbprint
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
        additionalProperties:
          type: boolean
        minProperties:
          type: integer
```

## The DisablePreventionRulePAPIObject object

```yaml
components:
  schemas:
    DisablePreventionRulePAPIObject:
      type: object
      properties:
        rule_id:
          type: string
          description: The unique identifier of the Disable Prevention rule.
        rule_name:
          type: string
          description: Name of the Disable Prevention rule.
        description:
          type: string
          description: Description explaining the purpose and behavior of the rule.
        platform:
          type: string
          description: Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
        conditions:
          type: object
          description: A combination of parameters configured during rule creation.
          properties:
            hash:
              type: string
              description: SHA256 hash
            path:
              type: string
              description: Path to the required files or folders
            signer:
              type: string
              description: Trusted signer
            command:
              type: string
              description: Command line argument
            sign_thumbprint:
              type: string
              description: Certificate thumbprint
        module_ids:
          type: array
          description: A list of module ids associated with the rule.
          items:
            type: integer
        profile_ids:
          type: array
          description: A list of profile ids to which the rule is applied.
          items:
            type: integer
        scope:
          type: string
          description: Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
        status:
          type: string
          description: Current state of the rule (for example, `enabled` or `disabled`).
        created_by:
          type: string
          description: Name of the user who created the rule.
        user_email:
          type: string
          description: Email address of the user associated with the creation or last modification of the rule.
        modification_time:
          type: integer
          format: int64
          description: Timestamp when the rule was last modified.
        associated_targets:
          type: array
          items:
            type: string
        suppress_issue:
          "$ref": "#/components/schemas/SuppressIssue"
    SuppressIssue:
      type: boolean
      default: false
      description: |-
        Whether to suppress issue generation for activity that matches the disable prevention rule.
        - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later.
        - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
```

## The DisablePreventionGetModulesPAPIRequest object

```yaml
components:
  schemas:
    DisablePreventionGetModulesPAPIRequest:
      type: object
      required:
      - platform
      properties:
        platform:
          type: string
          description: Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`.
```

## The DisablePreventionModulePAPIObject object

```yaml
components:
  schemas:
    DisablePreventionModulePAPIObject:
      type: object
      properties:
        module_id:
          type: integer
          description: Module ID associated with the rule.
        name:
          type: string
          description: Name of the security module.
        description:
          type: string
          description: Description of the disable prevention rule.
        profile_type:
          type: string
          description: Type of security profile.
        conditions_definition:
          type: object
          description: A combination of parameters configured during rule creation.
          properties:
            properties:
              type: object
              properties:
                hash:
                  type: object
                  description: SHA256 hash
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                path:
                  type: object
                  description: Path to the required files or folders
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                command:
                  type: object
                  description: Command line argument
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                signer:
                  type: object
                  description: Trusted signer
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
                sign_thumbprint:
                  type: object
                  description: Certificate thumbprint
                  properties:
                    type:
                      type: string
                    description:
                      type: string
                    minLength:
                      type: integer
        additionalProperties:
          type: boolean
        minProperties:
          type: integer
```

## The DisablePreventionAddRulePAPIRequest object

```yaml
components:
  schemas:
    DisablePreventionAddRulePAPIRequest:
      "$ref": "#/components/schemas/DisablePreventionModifyRulePAPIRequestBase"
    DisablePreventionModifyRulePAPIRequestBase:
      type: object
      required:
      - rule_name
      - platform
      - module_ids
      - conditions
      - status
      - scope
      properties:
        rule_name:
          type: string
          minLength: 1
          maxLength: 700
          description: Name of the disable prevention rule.
        description:
          type: string
          minLength: 1
          maxLength: 1000
          description: Description explaining the purpose and behavior of the rule.
        platform:
          type: string
          description: Indicates the operating system to which the rule applies. For example, `windows`, `linux`, or `macos`
        module_ids:
          type: array
          minLength: 1
          description: A list of module ids associated with the rule.
          items:
            type: integer
        conditions:
          type: object
          description: A combination of parameters configured during rule creation.
          properties:
            hash:
              type: string
              description: SHA256 hash
            path:
              type: string
              description: Path to the required files or folders
            signer:
              type: string
              description: Trusted signer
            command:
              type: string
              description: Command line argument
            sign_thumbprint:
              type: string
              description: Certificate thumbprint
        profile_ids:
          type: array
          description: A list of profile ids to which the rule is applied.
          nullable: true
          items:
            type: integer
        status:
          type: string
          description: Status of the rule (for example, `enabled` or `disabled`).
        scope:
          type: string
          description: Specifies the scope of the rule, such as `global` (All endpoints) or `profile` (Exception profiles).
        suppress_issue:
          "$ref": "#/components/schemas/SuppressIssue"
    SuppressIssue:
      type: boolean
      default: false
      description: |-
        Whether to suppress issue generation for activity that matches the disable prevention rule.
        - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later.
        - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
```

