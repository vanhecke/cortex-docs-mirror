# Models

Path: Cortex Cloud APIs > Disable Prevention Rule > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/disable-prevention-rule/models
Part: 3 of 3
## The DisablePreventionEditRulePAPIRequest object

```yaml
components:
  schemas:
    DisablePreventionEditRulePAPIRequest:
      allOf:
      - "$ref": "#/components/schemas/DisablePreventionModifyRulePAPIRequestBase"
      - type: object
        required:
        - rule_id
        properties:
          rule_id:
            type: string
            description: The unique identifier of the Disable Prevention rule.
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

## The DisablePreventionModifyRulePAPIRequestBase object

```yaml
components:
  schemas:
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

## The DisablePreventionDeleteRulesPAPIRequest object

```yaml
components:
  schemas:
    DisablePreventionDeleteRulesPAPIRequest:
      type: object
      required:
      - rule_ids
      properties:
        rule_ids:
          type: array
          minLength: 1
          description: The unique identifier of the Disable Prevention rule.
          items:
            type: string
```

## The SuppressIssue object

```yaml
components:
  schemas:
    SuppressIssue:
      type: boolean
      default: false
      description: |-
        Whether to suppress issue generation for activity that matches the disable prevention rule.
        - When `true`, prevention is disabled for the matched activity, and no issue, alert, or endpoint notification is generated. Requires Cortex XDR agent 9.4 or later.
        - When `false` (default), prevention remains enabled, and issues, alerts, and endpoint notifications are generated according to the applicable detection behavior.
```
