# Rules

Path: Cortex Cloud APIs > Compliance Controls > Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/rules
Server: https://{tenant}.xdr.{region}.paloaltonetworks.com
API version: Cortex Cloud
Operations for managing compliance rules

## Add compliance rules to a compliance control

> Add compliance rules to the specific compliance control. \
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  schemas:
    Rule:
      type: object
      required:
      - name
      - type
      - logical_id
      - scannable_assets
      - generate_findings
      - generate_issues
      - generate_scan_logs
      properties:
        name:
          type: string
          description: Rule name
        description:
          type: string
          description: Description of the rule
        type:
          type: string
          description: Rule type. `k8s` is deprecated; use `Kubernetes`. `CI_CD` is deprecated; use `CI/CD`.
          enum:
          - Identity
          - k8s
          - Kubernetes
          - VM
          - Config
          - Data
          - CI_CD
          - CI/CD
          - AI
          - ASM
          - Graph
          - Saas
        logical_id:
          type: string
          description: Logical identifier for the rule
        severity:
          type: string
          description: Rule severity level
          enum:
          - low
          - medium
          - high
          - critical
          default: low
        scannable_assets:
          type: array
          description: List of scannable asset types
          items:
            type: string
        remediation_steps:
          type: string
          description: Steps to remediate violations
        generate_findings:
          type: boolean
          description: Whether to generate findings for this rule
        generate_issues:
          type: boolean
          description: Whether to generate issues for this rule
        generate_scan_logs:
          type: boolean
          description: Whether to generate scan logs for this rule
    Error:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: object
              description: Additional error details
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/add_rules_to_control":
    post:
      summary: Add compliance rules to a compliance control
      description: "Add compliance rules to the specific compliance control. \n\n**Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management."
      operationId: addRulesToControl
      tags:
      - Rules
      requestBody:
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
                  - control_id
                  - rules
                  properties:
                    control_id:
                      type: string
                      description: Compliance control ID
                    rules:
                      type: array
                      items:
                        "$ref": "#/components/schemas/Rule"
      responses:
        '200':
          description: Rules added successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the rules were added successfully
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Delete rules from control

> Remove specific rules from the specified compliance control.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: API Key ID for authentication
    XDRAuthToken:
      type: apiKey
      in: header
      name: Authorization
      description: API Key for authentication
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
  schemas:
    Error:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: object
              description: Additional error details
paths:
  "/public_api/v1/compliance/delete_rules_from_control":
    post:
      summary: Delete rules from control
      description: |-
        Remove specific rules from the specified compliance control.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: deleteRulesFromControl
      tags:
      - Rules
      requestBody:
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
                  - control_id
                  - rules_ids
                  properties:
                    control_id:
                      type: string
                      description: Compliance control ID
                    rules_ids:
                      type: array
                      description: List of rule IDs to delete
                      items:
                        type: string
      responses:
        '200':
          description: Rules deleted successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the rules were successfully deleted from the compliance control
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
