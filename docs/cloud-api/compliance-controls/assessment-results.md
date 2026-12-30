# Assessment Results

Path: Cortex Cloud APIs > Compliance Controls > Assessment Results
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/assessment-results
Server: https://{tenant}.xdr.{region}.paloaltonetworks.com
API version: Cortex Cloud
Operations for managing assessment results

## Get assessment profile results

> Retrieve assessment profile results with optional filtering based on the last successful evaluation.\
> \
> **Filtering Support:**\
> - Field (`labels`): `contains`, `not_contains`\
> \
> **Note:** This API does not support sorting or pagination. Sorting will not take effect even if it is specified in the payload. The results will not return the results based on sorting'\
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
    GetAssessmentResultsRequest:
      type: object
      properties:
        request_data:
          type: object
          properties:
            filters:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentResultFilterObject"
              description: Array of filter objects
      required:
      - request_data
    AssessmentResultFilterObject:
      type: object
      description: Filter object for querying assessment results
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          enum:
          - labels
          description: Field to filter on (only 'labels' is supported)
        operator:
          type: string
          enum:
          - contains
          - not_contains
          description: |-
            Filter operator to apply. Valid values include:
            - `contains`
            - `not_contains`
        value:
          type: string
          description: Value to filter by
    AssessmentResultsResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of assessment results available
            result_count:
              type: integer
              description: Number of assessment results matching the applied filters
            standard_filter_count:
              type: integer
              description: Count from standard filter processing
            standard_total_count:
              type: integer
              description: Total count from standard processing
            data:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentResult"
              description: Array of assessment profile results
    AssessmentResult:
      type: object
      description: Individual assessment profile result data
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
    ErrorResponse:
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
              description: Error message describing what went wrong
            err_extra:
              type: object
              description: Additional error details
          required:
          - err_code
          - err_msg
  responses:
    BadRequest:
      description: Bad request - invalid input parameters
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Access denied - insufficient permissions
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/get_assessment_results":
    post:
      summary: Get assessment profile results
      description: |-
        Retrieve assessment profile results with optional filtering based on the last successful evaluation.

        **Filtering Support:**
        - Field (`labels`): `contains`, `not_contains`

        **Note:** This API does not support sorting or pagination. Sorting will not take effect even if it is specified in the payload. The results will not return the results based on sorting'

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getAssessmentProfileResults
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetAssessmentResultsRequest"
      responses:
        '200':
          description: Successfully retrieved assessment profile results
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AssessmentResultsResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      tags:
      - Assessment results
```
