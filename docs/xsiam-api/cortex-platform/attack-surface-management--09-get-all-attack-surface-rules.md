# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 9 of 10
## Get all Attack Surface Rules

> Get all or a subset of attack surface rules. \
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/get_attack_surface_rules":
    post:
      summary: Get all Attack Surface Rules
      description: "Get all or a subset of attack surface rules. \n\n**Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.\n"
      operationId: post-public_api-v1-get-attack-surface-rules
      parameters:
      - name: authorization
        in: header
        description: api-key
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: api-key-id
        required: true
        schema:
          type: string
      requestBody:
        description: ''
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetAttackSurfaceRulesRequest"
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetAttackSurfaceRulesResponse"
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '422':
          "$ref": "#/components/responses/UNPROCESSABLE_ENTITY"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
      tags:
      - Attack surface management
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
  responses:
    UNPROCESSABLE_ENTITY:
      description: Unprocessable Entity
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
```

## Remove Assets

> Remove certificates, domains (paid-level domains and subdomains), and IPv4 address ranges from your inventory. Remove up to 500 certificates, domains, or IP ranges per request.\
> \
> Removed assets appear the Asset Uploads/Removals table with the status **Removed**. Within 24 hours of submitting your request, assets are removed from the inventory. Within a few days, related cases, alerts, and services are also removed.\
> You cannot remove an asset that was uploaded in a previous upload request. \
> \
> When you remove a paid-level domain, related subdomains are also removed. When you remove an IPv4 range, the individual IPv4 addresses in that range are also removed.\
> \
> Required role: Instance Admin \
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/asm_management/remove_asm_data":
    post:
      summary: Remove Assets
      description: "Remove certificates, domains (paid-level domains and subdomains), and IPv4 address ranges from your inventory. Remove up to 500 certificates, domains, or IP ranges per request.\n\nRemoved assets appear the Asset Uploads/Removals table with the status **Removed**. Within 24 hours of submitting your request, assets are removed from the inventory. Within a few days, related cases, alerts, and services are also removed.\nYou cannot remove an asset that was uploaded in a previous upload request. \n\nWhen you remove a paid-level domain, related subdomains are also removed. When you remove an IPv4 range, the individual IPv4 addresses in that range are also removed.\n\nRequired role: Instance Admin \n\n**Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on."
      operationId: post-public_api-v1-asm_management-remove_asm_data
      parameters:
      - name: authorization
        in: header
        description: "{api-key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api-key-id}"
        required: true
        schema:
          type: string
      requestBody:
        description: The assets to remove.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    asset_type:
                      type: string
                      enum:
                      - certificate
                      - domain
                      - ip_range
                      description: The type of asset being removed.
                    asset_identifiers:
                      type: array
                      description: "A list of one or more assets you want to add to the inventory. Note the following:\n- All assets in a request must be of the same asset type.\n- For IP ranges, the accepted format is first-last or CIDR format. \n- Individual IP addresses can be listed using either CIDR notation (for example, 8.8.8.8/32) or first-last format (for example, 8.8.8.8-8.8.8.8)."
                      items:
                        type: string
                  required:
                  - asset_type
                  - asset_identifiers
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '401':
          description: Unauthorized. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '403':
          description: Forbidden access.  The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
        '422':
          description: 'Unprocessable Entity '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/Error"
        '500':
          description: Internal Server Error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/DefaultApiErrorResponse"
      tags:
      - Attack surface management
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

