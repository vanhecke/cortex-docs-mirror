# Assessment Profiles

Path: Cortex Cloud APIs > Compliance Controls > Assessment Profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/assessment-profiles
Part: 3 of 3
## Add assessment profile

> Create a custom compliance assessment profile that is tailored to your own business needs and organizational policies.\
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
    Conflict:
      description: Conflict - duplicate resource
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
paths:
  "/public_api/v1/compliance/add_assessment_profile":
    post:
      summary: Add assessment profile
      description: |-
        Create a custom compliance assessment profile that is tailored to your own business needs and organizational policies.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: addAssessmentProfile
      tags:
      - Assessment profiles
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
                  - profile_name
                  - asset_group_id
                  - standard_id
                  properties:
                    profile_name:
                      type: string
                      description: Name of the assessment profile
                    asset_group_id:
                      type: string
                      description: Asset Group ID
                    standard_id:
                      type: string
                      description: Standard ID
                    description:
                      type: string
                      description: Description of the assessment profile
                    report_targets:
                      type: array
                      description: Assessment profile targets
                      items:
                        type: string
                        format: email
                    report_type:
                      type: string
                      description: "Assessment profile report type. Valid values include:\n- `ALL`\n- `PDF`\n- `CSV`\n- `NONE` "
                      enum:
                      - ALL
                      - PDF
                      - CSV
                      - NONE
                    evaluation_frequency:
                      type: string
                      description: Assessment report evaluation frequency
                      format: cron
      responses:
        '200':
          description: Successfully created assessment profile
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the assessment profile creation succeeded
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Edit assessment profile

> Edit an existing compliance custom assessment profile.\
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
    EditAssessmentProfileRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          required:
          - id
          properties:
            id:
              type: string
              description: Assessment profile ID
            enabled:
              oneOf:
              - type: string
                enum:
                - 'yes'
                - 'no'
                description: |-
                  Whether the assessment profile is enabled. Valid values are:
                  - `yes`
                  - `no`
              - type: boolean
                description: Whether the assessment profile is enabled
              description: Enable or disable the assessment profile
            profile_name:
              type: string
              description: Name of the assessment profile
            description:
              type: string
              description: Description of the assessment profile
            report_targets:
              type: array
              description: List of email addresses for reports
              items:
                type: string
                format: email
            report_type:
              type: string
              enum:
              - ALL
              - PDF
              - CSV
              - NONE
              description: |-
                Type of reporting. Valid values include:
                - `ALL`
                - `PDF`
                - `CSV`
                - `NONE`
            evaluation_frequency:
              type: string
              description: Cron expression for assessment report evaluation frequency
              format: cron
            asset_group_id:
              type: integer
              description: Asset group ID
            standard_id:
              type: string
              description: Compliance standard ID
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
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
    Conflict:
      description: Conflict - duplicate resource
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
  "/public_api/v1/compliance/edit_assessment_profile":
    post:
      summary: Edit assessment profile
      description: |-
        Edit an existing compliance custom assessment profile.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: editAssessmentProfile
      tags:
      - Assessment profiles
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                '':
                  "$ref": "#/components/schemas/EditAssessmentProfileRequest"
      responses:
        '200':
          description: Successfully updated assessment profile
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Delete assessment profile

> Delete an assessment profile specified by its ID.\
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
    NotFound:
      description: Resource not found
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
paths:
  "/public_api/v1/compliance/delete_assessment_profile":
    post:
      summary: Delete assessment profile
      description: |-
        Delete an assessment profile specified by its ID.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: deleteAssessmentProfile
      tags:
      - Assessment profiles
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
                  - id
                  properties:
                    id:
                      type: string
                      description: Assessment profile ID
      responses:
        '200':
          description: Successfully deleted assessment profile
          content:
            application/json:
              schema:
                type: object
                properties:
                  success:
                    type: boolean
                    description: Whether the assessment profile deletion succeeded
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
