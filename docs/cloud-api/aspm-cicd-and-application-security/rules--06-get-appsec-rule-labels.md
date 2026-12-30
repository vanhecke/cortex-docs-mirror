# Rules

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/rules
Part: 6 of 6
## Get AppSec rule labels

> Get a list of all of the Application Security rule labels.\
> \
> **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

```yaml
security: []
paths:
  "/public_api/appsec/v1/rules/rule-labels":
    get:
      summary: Get AppSec rule labels
      description: |-
        Get a list of all of the Application Security rule labels.

        **Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.
      operationId: GetLabels
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetLabelsResponse"
      tags:
      - Rules
components:
  schemas:
    GetLabelsResponse:
      type: object
      title: GetLabelsResponse
      description: A list of labels
      additionalProperties: false
      properties:
        labels:
          type: array
          items:
            type: string
```

## Create an AppSec rule validation

```yaml
security: []
paths:
  "/public_api/appsec/v1/rules/validate":
    post:
      operationId: ValidateCustomRule
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ValidateCodeResponse"
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              items:
                "$ref": "#/components/schemas/ValidateCustomRuleRequestParams"
              type: array
      summary: Create an AppSec rule validation
      tags:
      - Rules
      description: "**Required license:** Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on."
components:
  schemas:
    ValidateCodeResponse:
      anyOf:
      - properties:
          frameworksErrors:
            type: array
            items:
              "$ref": "#/components/schemas/FrameworkErrorsResponseData"
      - properties:
          isValid:
            type: boolean
      type: object
    FrameworkErrorsResponseData:
      type: object
      title: FrameworkErrorsResponseData
      additionalProperties: false
      properties:
        framework:
          "$ref": "#/components/schemas/FrameworkName"
        errors:
          type: array
          items:
            type: string
    FrameworkName:
      type: string
      enum:
      - ARM
      - BICEP
      - CLOUDFORMATION
      - KUBERNETES
      - TERRAFORM
      title: FrameworkName
      description: Name of the configured Infrastructure as Code (IaC) framework for this rule definition. **Note:** Applicable only when `scanner` is set to `IAC`.
    ValidateCustomRuleRequestParams:
      properties:
        framework:
          "$ref": "#/components/schemas/FrameworkName"
        definition:
          type: string
      required:
      - framework
      - definition
      type: object
      additionalProperties: false
```
