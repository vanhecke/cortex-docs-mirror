# Policies

Path: Cortex XSIAM APIs > Cloud Workload Protection > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-workload-protection/policies
Part: 4 of 5
## Get CWP Policies (v1)

> Cloud Workload Policies help you prevent and manage security violations in your cloud runtime instances. They enable you to apply detection logic to specific asset groups at the desired SDLC stage, and define what action needs to be taken if the conditions are met.\
> \
> Get all CWP policies of the given type. Default behavior is all.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/cwp/policies":
    get:
      summary: Get CWP Policies (v1)
      operationId: getCwpPolicies
      description: |-
        Cloud Workload Policies help you prevent and manage security violations in your cloud runtime instances. They enable you to apply detection logic to specific asset groups at the desired SDLC stage, and define what action needs to be taken if the conditions are met.

        Get all CWP policies of the given type. Default behavior is all.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
      parameters:
      - name: types
        in: query
        description: The policy type
        schema:
          type: array
          items:
            "$ref": "#/components/schemas/PolicyType"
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
          description: Success
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetPoliciesResponse"
        '400':
          description: Client error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
      tags:
      - Policies
components:
  schemas:
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    GetPoliciesResponse:
      type: array
      description: The response you get when calling the `get policies` path
      items:
        "$ref": "#/components/schemas/PolicyData"
    PolicyData:
      type: object
      description: The schema of a policy
      required:
      - type
      - name
      - description
      - evaluationStage
      - rulesIds
      - condition
      - assetGroupsIDs
      - action
      - severity
      - missingInformationAction
      properties:
        id:
          type: string
        revision:
          type: integer
        createdAt:
          type: string
          format: date-time
        modifiedAt:
          type: string
          format: date-time
        type:
          "$ref": "#/components/schemas/PolicyType"
        createdBy:
          type: string
        disabled:
          type: boolean
        name:
          type: string
        description:
          type: string
        evaluationModes:
          type: array
          items:
            "$ref": "#/components/schemas/EvaluationMode"
        evaluationStage:
          "$ref": "#/components/schemas/EvaluationStage"
        rulesIds:
          type: array
          description: |-
            The UUIDs of the rules that define the condition
            The `rulesIds` field is only required for non-compliance policies.
          items:
            type: string
        condition:
          type: string
          format: byte
          description: The `condition` field is only required for non-compliance policies.
        exception:
          type: string
          format: byte
        assetScope:
          type: string
          format: byte
        assetGroupsIDs:
          type: array
          items:
            type: integer
        assetGroups:
          type: array
          items:
            type: string
        action:
          "$ref": "#/components/schemas/PolicyAction"
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        missingInformationAction:
          "$ref": "#/components/schemas/PolicyAction"
        remediationGuidance:
          type: string
    EvaluationMode:
      type: string
      nullable: true
      enum:
      - PERIODIC
      - CONTINUOUS
      -
      description: One of the supported evaluation modes
    EvaluationStage:
      type: string
      nullable: true
      enum:
      - CI
      - RUNTIME
      - DEPLOY
      -
      description: One of the supported evaluation stages
    PolicyAction:
      type: string
      nullable: true
      enum:
      - ISSUE
      - PREVENT
      -
      description: One of the supported policy actions
    PolicySeverity:
      type: string
      nullable: true
      enum:
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
      -
      description: One of the supported policy severities
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

## Add CWP Policies (v1)

> Add CWP policy instances.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/cwp/policies":
    post:
      summary: Add CWP Policies (v1)
      operationId: postCwpPolicies
      description: |-
        Add CWP policy instances.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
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
        description: Policy to add.
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/PolicyData"
      responses:
        '201':
          description: Success
          content:
            application/json; charset=UTF-8:
              schema:
                type: object
                properties:
                  id:
                    type: string
        '400':
          description: Client error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
      tags:
      - Policies
components:
  schemas:
    PolicyData:
      type: object
      description: The schema of a policy
      required:
      - type
      - name
      - description
      - evaluationStage
      - rulesIds
      - condition
      - assetGroupsIDs
      - action
      - severity
      - missingInformationAction
      properties:
        id:
          type: string
        revision:
          type: integer
        createdAt:
          type: string
          format: date-time
        modifiedAt:
          type: string
          format: date-time
        type:
          "$ref": "#/components/schemas/PolicyType"
        createdBy:
          type: string
        disabled:
          type: boolean
        name:
          type: string
        description:
          type: string
        evaluationModes:
          type: array
          items:
            "$ref": "#/components/schemas/EvaluationMode"
        evaluationStage:
          "$ref": "#/components/schemas/EvaluationStage"
        rulesIds:
          type: array
          description: |-
            The UUIDs of the rules that define the condition
            The `rulesIds` field is only required for non-compliance policies.
          items:
            type: string
        condition:
          type: string
          format: byte
          description: The `condition` field is only required for non-compliance policies.
        exception:
          type: string
          format: byte
        assetScope:
          type: string
          format: byte
        assetGroupsIDs:
          type: array
          items:
            type: integer
        assetGroups:
          type: array
          items:
            type: string
        action:
          "$ref": "#/components/schemas/PolicyAction"
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        missingInformationAction:
          "$ref": "#/components/schemas/PolicyAction"
        remediationGuidance:
          type: string
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    EvaluationMode:
      type: string
      nullable: true
      enum:
      - PERIODIC
      - CONTINUOUS
      -
      description: One of the supported evaluation modes
    EvaluationStage:
      type: string
      nullable: true
      enum:
      - CI
      - RUNTIME
      - DEPLOY
      -
      description: One of the supported evaluation stages
    PolicyAction:
      type: string
      nullable: true
      enum:
      - ISSUE
      - PREVENT
      -
      description: One of the supported policy actions
    PolicySeverity:
      type: string
      nullable: true
      enum:
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
      -
      description: One of the supported policy severities
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

## Get a CWP Policy by ID (v1)

> Get a CWP policy by its ID.\
> \
> **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/cwp/policies/{id}":
    get:
      summary: Get a CWP Policy by ID (v1)
      operationId: getCwpPoliciesId
      description: |-
        Get a CWP policy by its ID.

        **Required license:** Requires the Cortex Cloud Runtime Security add-on. Not available in Cortex XSIAM Enterprise Plus.
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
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
          description: Success
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PolicyData"
        '404':
          description: Policy ID not found
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
        '500':
          description: Service had unexpected internal error
          content:
            application/json; charset=UTF-8:
              schema:
                "$ref": "#/components/schemas/PublicAPIErrorResponse"
      tags:
      - Policies
components:
  schemas:
    PolicyData:
      type: object
      description: The schema of a policy
      required:
      - type
      - name
      - description
      - evaluationStage
      - rulesIds
      - condition
      - assetGroupsIDs
      - action
      - severity
      - missingInformationAction
      properties:
        id:
          type: string
        revision:
          type: integer
        createdAt:
          type: string
          format: date-time
        modifiedAt:
          type: string
          format: date-time
        type:
          "$ref": "#/components/schemas/PolicyType"
        createdBy:
          type: string
        disabled:
          type: boolean
        name:
          type: string
        description:
          type: string
        evaluationModes:
          type: array
          items:
            "$ref": "#/components/schemas/EvaluationMode"
        evaluationStage:
          "$ref": "#/components/schemas/EvaluationStage"
        rulesIds:
          type: array
          description: |-
            The UUIDs of the rules that define the condition
            The `rulesIds` field is only required for non-compliance policies.
          items:
            type: string
        condition:
          type: string
          format: byte
          description: The `condition` field is only required for non-compliance policies.
        exception:
          type: string
          format: byte
        assetScope:
          type: string
          format: byte
        assetGroupsIDs:
          type: array
          items:
            type: integer
        assetGroups:
          type: array
          items:
            type: string
        action:
          "$ref": "#/components/schemas/PolicyAction"
        severity:
          "$ref": "#/components/schemas/PolicySeverity"
        missingInformationAction:
          "$ref": "#/components/schemas/PolicyAction"
        remediationGuidance:
          type: string
    PolicyType:
      type: string
      nullable: true
      enum:
      - COMPLIANCE
      - MALWARE
      - SECRET
      - TRUSTED_IMAGES
      description: One of the supported policy types
    EvaluationMode:
      type: string
      nullable: true
      enum:
      - PERIODIC
      - CONTINUOUS
      -
      description: One of the supported evaluation modes
    EvaluationStage:
      type: string
      nullable: true
      enum:
      - CI
      - RUNTIME
      - DEPLOY
      -
      description: One of the supported evaluation stages
    PolicyAction:
      type: string
      nullable: true
      enum:
      - ISSUE
      - PREVENT
      -
      description: One of the supported policy actions
    PolicySeverity:
      type: string
      nullable: true
      enum:
      - LOW
      - MEDIUM
      - HIGH
      - CRITICAL
      -
      description: One of the supported policy severities
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

