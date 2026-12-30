# Results

Path: Cortex Cloud APIs > Compliance Controls > Results
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/results
Server: https://{tenant}.xdr.{region}.paloaltonetworks.com
API version: Cortex Cloud
Operations for retrieving compliance results and findings

## Get control failed results

> Get the failed findings and issues for a specific compliance control.\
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
    Findings:
      title: Findings
      type: object
      properties:
        ids:
          type: array
          items:
            type: string
    Issues:
      type: array
      items:
        type: object
        properties:
          name:
            type: string
            description: Severity name
          pretty_name:
            type: string
          value:
            type: integer
            description: The number of issues with this level of severity
          ids:
            type: array
            description: List of issue IDs with this level of severity
            items:
              type: string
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
  "/public_api/v1/compliance/get_control_failed_results":
    post:
      summary: Get control failed results
      description: |-
        Get the failed findings and issues for a specific compliance control.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getControlFailedResults
      tags:
      - Results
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
                  - control_revision
                  - assessment_profile_revision
                  - last_evaluation_time
                  properties:
                    control_revision:
                      type: string
                      description: Compliance control revision ID
                    assessment_profile_revision:
                      type: string
                      description: Assessment profile revision ID
                    last_evaluation_time:
                      type: integer
                      format: int64
                      description: Last evaluation timestamp (epoch time in milliseconds)
      responses:
        '200':
          description: Successfully retrieved failed results
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        properties:
                          findings:
                            type: array
                            items:
                              "$ref": "#/components/schemas/Findings"
                          issues:
                            type: array
                            items:
                              "$ref": "#/components/schemas/Issues"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Get rule failed results

> Get the failed findings and issues for a specific rule.\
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
    Findings:
      title: Findings
      type: object
      properties:
        ids:
          type: array
          items:
            type: string
    Issues:
      type: array
      items:
        type: object
        properties:
          name:
            type: string
            description: Severity name
          pretty_name:
            type: string
          value:
            type: integer
            description: The number of issues with this level of severity
          ids:
            type: array
            description: List of issue IDs with this level of severity
            items:
              type: string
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
  "/public_api/v1/compliance/get_rule_failed_results":
    post:
      summary: Get rule failed results
      description: |-
        Get the failed findings and issues for a specific rule.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getRuleFailedResults
      tags:
      - Results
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
                  - control_revision
                  - assessment_profile_revision
                  - last_evaluation_time
                  - rule_id
                  properties:
                    control_revision:
                      type: string
                      description: Compliance control revision ID
                    assessment_profile_revision:
                      type: string
                      description: Assessment profile revision ID
                    last_evaluation_time:
                      type: integer
                      format: int64
                      description: Last evaluation timestamp (epoch time in milliseconds)
                    rule_id:
                      type: string
                      description: Rule ID
      responses:
        '200':
          description: Successfully retrieved rule failed results
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      data:
                        type: object
                        properties:
                          findings:
                            type: array
                            items:
                              "$ref": "#/components/schemas/Findings"
                          issues:
                            type: array
                            items:
                              "$ref": "#/components/schemas/Issues"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
