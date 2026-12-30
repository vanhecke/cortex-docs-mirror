# Cases

Path: Cortex XSIAM APIs > Cases APIs > Cases
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cases-apis/cases
Part: 3 of 5
## Update existing case

> Update an existing case in the system. **Users can only update one case at a time.**\
> \
> At least one valid update field must be provided in `update_data`. An empty `update_data` object will return a 400 error. All field values must be non-null.\
> \
> ### Update Fields\
> \
> See the Update Fields for more details.\
> \
> Setting or clearing `user_severity` requires the **Change Severity** RBAC permission (`change_case_issue_severity`). If the caller lacks it, the API returns `403 Forbidden` for any request that includes `user_severity`, including an empty string.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/update/{case-id}":
    post:
      summary: Update existing case
      description: |-
        Update an existing case in the system. **Users can only update one case at a time.**

        At least one valid update field must be provided in `update_data`. An empty `update_data` object will return a 400 error. All field values must be non-null.

        ### Update Fields

        See the [Update Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#update-fields) for more details.

        Setting or clearing `user_severity` requires the **Change Severity** RBAC permission (`change_case_issue_severity`). If the caller lacks it, the API returns `403 Forbidden` for any request that includes `user_severity`, including an empty string.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: updateCase
      parameters:
      - name: case-id
        in: path
        description: Numeric ID of the case to update
        required: true
        schema:
          type: integer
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
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    update_data:
                      "$ref": "#/components/schemas/UpdateCase"
      responses:
        '204':
          description: Case updated successfully
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Cases
components:
  schemas:
    UpdateCase:
      type: object
      properties:
        status_progress:
          type: string
          description: 'Status to set on the case. Built-in values: ''New'', ''In Progress'', ''Resolved''. Values are case-insensitive. Additional custom statuses may be configured per tenant and case domain. If an invalid status is provided, the API will return an error listing the valid options.'
        resolve_reason:
          type: string
          description: Resolution reason when status_progress is set to 'Resolved'. Required when resolving a case. The built-in values listed below may vary per tenant and case domain; additional custom resolution reasons may also be available. If an invalid value is provided, the API will return an error listing the valid options for that specific case.
          enum:
          - Resolved - Known Issue
          - Resolved - Duplicate Case
          - Resolved - False Positive
          - Resolved - Other
          - Resolved - True Positive
          - Resolved - Security Testing
        resolve_comment:
          type: string
          description: Free-text comment to add when resolving the case. Only applicable when status_progress is set to 'Resolved'.
        notes:
          type: string
          description: Free-text notes associated with the case. Can be set independently of status changes.
        user_severity:
          type: string
          description: 'User-defined severity override (lowercase). Use an empty string to clear the severity. Allowed values: ''low'', ''medium'', ''high'', ''critical''. Requires the Change Severity (change_case_issue_severity) RBAC permission; otherwise the API returns 403.'
          enum:
          - low
          - medium
          - high
          - critical
        assigned_user:
          type: string
          description: Email address of the user to assign the case to. Must be a valid Cortex XDR user email.
        case_team:
          type: array
          description: Team members assigned to the case.
          items:
            type: object
            properties:
              id:
                type: string
                description: Identifier of the team member (user email or group id).
              member_type:
                type: string
                enum:
                - USER
                - GROUP
                description: Type of the team member.
              team_role:
                type: string
                enum:
                - OWNER
                - MEMBER
                description: Role of the team member.
        access_mode:
          type: string
          enum:
          - CASE_SCOPE
          - TEAM_ONLY
          description: 'Access mode for the case. CASE_SCOPE: standard SBAC. TEAM_ONLY: restrict to case_team members.'
      additionalProperties:
        description: Custom field values. Use the custom field name as the property key.
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Forbidden:
      description: Forbidden. The caller lacks the required permission or scope for this action.
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

## Retrieve case artifacts

> This endpoint retrieves the artifacts for a given case_id.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/artifacts/{case-id}/":
    get:
      summary: Retrieve case artifacts
      description: |-
        This endpoint retrieves the artifacts for a given case_id.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: getCaseArtifacts
      parameters:
      - name: case-id
        in: path
        description: Numeric ID of the case
        required: true
        schema:
          type: integer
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
      responses:
        '200':
          description: Successful response with case artifacts
          content:
            application/json:
              schema:
                type: array
                items:
                  "$ref": "#/components/schemas/CaseArtifact"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Cases
components:
  schemas:
    CaseArtifact:
      type: object
      properties:
        case_id:
          type: integer
          description: Case ID for which the artifacts are fetched
        network_artifacts:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/Artifact"
            TOTAL_COUNT:
              type: integer
        file_artifacts:
          type: object
          properties:
            DATA:
              type: array
              items:
                "$ref": "#/components/schemas/Artifact"
            TOTAL_COUNT:
              type: integer
    Artifact:
      type: object
      properties:
        artifact_id:
          type: string
          description: Unique identifier for the artifact
        file_name:
          type: string
          description: File name for the artifact
        file_sha256:
          type: string
          description: File sha256 for the artifact
        file_signature_status:
          type: string
          description: File signature for the artifact
        file_wildfire_verdict:
          type: string
          description: File wildfire verdict for the artifact
        is_malicious:
          type: boolean
          description: Indicates if the artifact is malicious
        is_manual:
          type: boolean
          description: Indicates if the artifact is manual
        is_process:
          type: boolean
          description: Indicates if the artifact is related to a process
        low_confidence:
          type: boolean
          description: Indicates the artifact confidence
        type:
          type: string
          description: Type of the artifact
  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

## Get cases schema

> Returns the schema of all available case fields, including core fields and tenant-specific custom fields. Each entry includes the field name, a human-readable display name, and the data type.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/schema":
    get:
      summary: Get cases schema
      description: |-
        Returns the schema of all available case fields, including core fields and tenant-specific custom fields. Each entry includes the field name, a human-readable display name, and the data type.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      operationId: getCasesSchema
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
      responses:
        '200':
          description: Successful response with cases schema
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    items:
                      "$ref": "#/components/schemas/CaseSchemaField"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
      tags:
      - Cases
components:
  schemas:
    CaseSchemaField:
      type: object
      description: Describes a single field in the cases schema
      properties:
        field_name:
          type: string
          description: Internal field name used to identify the case field
        field_pretty_name:
          type: string
          description: Human-readable display name for the field
        data_type:
          type: string
          description: Data type of the field value (e.g. TEXT, INT, TIMESTAMP, BOOLEAN, ARRAY, JSON)
  responses:
    Unauthorized:
      description: Unauthorized access
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
    InternalError:
      description: Internal server error
      content:
        application/json:
          schema:
            type: object
            properties:
              error:
                type: string
```

