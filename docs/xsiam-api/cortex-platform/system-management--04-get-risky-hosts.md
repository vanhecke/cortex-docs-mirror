# System Management

Path: Cortex XSIAM APIs > Cortex Platform > System Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/system-management
Part: 4 of 4
## Get Risky Hosts

> Retrieve a list of endpoints with the highest risk score in your environment along with the reason for each score.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.

```yaml
paths:
  "/public_api/v1/get_risky_hosts":
    post:
      tags:
      - System management
      summary: Get Risky Hosts
      description: |-
        Retrieve a list of endpoints with the highest risk score in your environment along with the reason for each score.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Threat Intel Management add-on.
      operationId: post-public_api-v1-get_risky_hosts
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    description: JSON object containing the query result.
                    items:
                      type: object
                      properties:
                        type:
                          type: string
                          description: Form of identification element.
                        id:
                          type: string
                          description: Identification value of the type field.
                        score:
                          type: integer
                          description: The score assigned to the endpoint.
                        norm_risk_score:
                          type: integer
                          description: Normalization of the risk score.
                          minimum: 0
                          maximum: 1000
                        risk_level:
                          type: string
                          enum:
                          - LOW
                          - MED
                          - HIGH
                          description: The risk level.
                        reasons:
                          type: array
                          description: Details describing when and which case name affected the endpoint score.
                          items:
                            type: object
                            properties:
                              date created:
                                type: string
                              description:
                                type: string
                              severity:
                                type: string
                              status:
                                type: string
                              points:
                                type: integer
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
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
