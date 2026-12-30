# Models

Path: Cortex Cloud APIs > Unified Rules > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/unified-rules/models
Part: 10 of 10
## The UpdateUnifiedRuleRequest object

```yaml
components:
  schemas:
    UpdateUnifiedRuleRequest:
      description: The request body for updating a unified rule pair. Include only the rule object or fields you want to update. You can update the CSPM rule, the AppSec rule, or both in a single request.
      properties:
        cspm:
          description: The fields to update on the CSPM rule. Include only the fields you want to change.
          allOf:
          - "$ref": "#/components/schemas/Partial_CspmRule_"
        appsec:
          description: The fields to update on the AppSec rule. Include only the fields you want to change.
          allOf:
          - "$ref": "#/components/schemas/Partial_Omit_ModifyRuleParams.cspmRuleId__"
      type: object
      additionalProperties: false
    Partial_CspmRule_:
      description: A partial update object for a CSPM rule. All fields are optional. Include only the fields you want to update.
      properties:
        id:
          type: string
          description: Unique identifier of the CSPM rule. Read-only in update requests.
        type:
          type: string
          description: The type classification of the CSPM rule.
        name:
          type: string
          description: The updated display name for the CSPM rule.
        severity:
          type: string
          description: 'The updated priority level for findings detected by this CSPM rule. Accepted values: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`.'
        owner:
          type: string
          description: The updated owner of the CSPM rule.
        description:
          type: string
          description: The updated human-readable explanation of what the CSPM rule checks.
        enabled:
          type: boolean
          description: Whether the CSPM rule should be active. Set to `true` to enable or `false` to disable.
        deleted:
          type: boolean
          description: Whether the CSPM rule should be soft-deleted.
        systemDefault:
          type: boolean
          description: Indicates whether this is a system-provided rule. Read-only in update requests.
        assetTypes:
          items:
            type: string
          type: array
          description: The updated list of cloud asset types that this CSPM rule evaluates.
        providers:
          items:
            type: string
          type: array
          description: The updated list of cloud providers associated with this CSPM rule.
        labels:
          items:
            type: string
          type: array
          description: The updated list of user-defined labels for the CSPM rule.
        complianceMetadata:
          items:
            "$ref": "#/components/schemas/Record_string.unknown_"
          type: array
          description: The updated compliance framework metadata for the CSPM rule.
        metadata:
          description: The updated key-value metadata for the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        query:
          description: The updated query definition for the CSPM rule.
          allOf:
          - "$ref": "#/components/schemas/Record_string.unknown_"
        version:
          type: string
          description: The updated version identifier of the CSPM rule definition.
        lastModifiedBy:
          type: string
          description: The username of the user who last modified this CSPM rule. Read-only in update requests.
    Record_string.unknown_:
      properties: {}
      additionalProperties: {}
      type: object
      description: A generic key-value map where keys are strings and values can be any type. Used for flexible metadata and query structures.
    Partial_Omit_ModifyRuleParams.cspmRuleId__:
      description: A partial update object for an AppSec rule in a unified rule pair. Currently supports updating labels only.
      properties:
        labels:
          items:
            type: string
          type: array
          description: The updated list of user-defined labels for the AppSec rule.
```
