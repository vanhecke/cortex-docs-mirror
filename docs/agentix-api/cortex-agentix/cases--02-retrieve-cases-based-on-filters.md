# Cases

Path: Cortex AgentiX APIs > Cortex Agentix > Cases
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/cases
Part: 2 of 3
## Retrieve Cases based on filters

> This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering by `case_id`, `case_domain`, `status_progress`, `severity`, and `creation_time`, along with sorting and pagination.\
> \
> Request Body:\
> - `request_data`: Object containing filter criteria\
>   - `filters`: Array of filter objects\
>     - `field`: String (enum: 'case_id', 'case_domain', 'severity', 'creation_time', 'status_progress')\
>     - `operator`: String (enum: 'in', 'gte', 'lte')\
>     - `value`: Array of integers/strings or single integer\
> - `search_from`: Integer (default: 0) - Starting index for pagination\
> - `search_to`: Integer (default: 100) - Ending index for pagination\
> - `sort`: Object for sorting results\
>   - `field`: String (enum: 'creation_time', 'severity', 'case_id')\
>   - `keyword`: String (enum: 'asc', 'desc') - Sort order

```yaml
paths:
  "/public_api/v1/case/search":
    post:
      tags:
      - Cases
      summary: Retrieve Cases based on filters
      description: |-
        This endpoint retrieves a list of cases that match the specified filter criteria. It supports filtering by `case_id`, `case_domain`, `status_progress`, `severity`, and `creation_time`, along with sorting and pagination.

        Request Body:
        - `request_data`: Object containing filter criteria
          - `filters`: Array of filter objects
            - `field`: String (enum: 'case_id', 'case_domain', 'severity', 'creation_time', 'status_progress')
            - `operator`: String (enum: 'in', 'gte', 'lte')
            - `value`: Array of integers/strings or single integer
        - `search_from`: Integer (default: 0) - Starting index for pagination
        - `search_to`: Integer (default: 100) - Ending index for pagination
        - `sort`: Object for sorting results
          - `field`: String (enum: 'creation_time', 'severity', 'case_id')
          - `keyword`: String (enum: 'asc', 'desc') - Sort order
      operationId: getCases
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
                    filters:
                      type: array
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - case_id
                            - case_domain
                            - severity
                            - creation_time
                            - status_progress
                            description: Specifies the field to filter cases by.
                          operator:
                            type: string
                            enum:
                            - in
                            - gte
                            - lte
                            description: Comparison operator to use with the filter.
                          value:
                            description: Value(s) for filtering the cases.
                            oneOf:
                            - type: array
                              items:
                                type: integer
                            - type: array
                              items:
                                type: string
                            - type: integer
                    search_from:
                      type: integer
                      description: Starting index for pagination.
                      default: 0
                    search_to:
                      type: integer
                      description: Ending index for pagination.
                      default: 100
                    sort:
                      type: object
                      properties:
                        field:
                          type: string
                          enum:
                          - case_id
                          - severity
                          - creation_time
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: Sort order (ascending or descending).
      responses:
        '200':
          description: Successful response with cases
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      TOTAL_COUNT:
                        type: integer
                      FILTER_COUNT:
                        type: integer
                      DATA:
                        type: array
                        items:
                          "$ref": "#/components/schemas/Case"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    Case:
      type: object
      properties:
        case_id:
          type: string
          description: Unique identifier for the case
        creation_time:
          type: string
          description: Timestamp of case creation
          format: date-time
        owner:
          type: string
          description: Owner of the case
        case_domain:
          type: string
          description: Domain associated with the case
        auto_resolve_case:
          type: boolean
          description: Indicates if the case is auto-resolved
        custom_fields:
          type: object
          description: Custom fields for additional metadata
        status_progress:
          type: string
          enum:
          - NEW
          - UNDER_INVESTIGATION
          - RESOLVED
        resolve_reason:
          type: string
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        resolve_comment:
          type: string
        last_modified:
          type: integer
          description: Timestamp of last modification
          format: int64
        score:
          type: integer
          description: Score assigned to the case
          format: int32
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        description:
          type: string
          description: Detailed description of the case
        scoring_type:
          type: string
          description: Scoring type applied to the case
        assigned_to:
          type: string
          description: ID of the assigned user
        assigned_to_name:
          type: string
          description: Name of the assigned user
        is_cloud:
          type: boolean
          description: Indicates if the case is cloud-based
        is_automated:
          type: boolean
          description: Indicates if the case is automated
        issues:
          type: array
          items:
            type: string
            description: Unique identifier for the issue
        assets:
          type: array
          items:
            type: string
            description: Unique identifier for the asset
        artifacts:
          type: array
          items:
            type: string
            description: Unique identifier for the artifact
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

## Update existing case

> Update an existing case in the system. **Users can only update one case at a time.**  \
> - At least one of the following fields is **mandatory**:  \
>   - case_id  

```yaml
paths:
  "/public_api/v1/case/update/{case-id}":
    post:
      tags:
      - Cases
      summary: Update existing case
      description: "Update an existing case in the system. **Users can only update one case at a time.**  \n- At least one of the following fields is **mandatory**:  \n  - case_id  \n"
      operationId: updateCase
      parameters:
      - name: case-id
        in: path
        description: Numeric ID of the case to update
        required: true
        schema:
          type: integer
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
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    UpdateCase:
      type: object
      properties:
        status_progress:
          type: string
          enum:
          - NEW
          - UNDER_INVESTIGATION
          - RESOLVED
        resolve_reason:
          type: string
          enum:
          - RESOLVED_KNOWN_ISSUE
          - RESOLVED_DUPLICATE
          - RESOLVED_FALSE_POSITIVE
          - RESOLVED_OTHER
          - RESOLVED_TRUE_POSITIVE
          - RESOLVED_SECURITY_TESTING
          - RESOLVED_FIXED
          - RESOLVED_DISMISSED
        resolve_comment:
          type: string
      required:
      - status_progress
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

## Retrieve Case Artifacts by Case ID

```yaml
paths:
  "/public_api/v1/case/artifacts/{case-id}":
    get:
      tags:
      - Cases
      summary: Retrieve Case Artifacts by Case ID
      description: This endpoint retrieves the artifacts for a given case_id
      operationId: getCaseArtifacts
      parameters:
      - name: case-id
        in: path
        description: Numeric ID of the case
        required: true
        schema:
          type: integer
      responses:
        '200':
          description: Successful response with cases
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      TOTAL_COUNT:
                        type: integer
                      FILTER_COUNT:
                        type: integer
                      DATA:
                        type: array
                        items:
                          "$ref": "#/components/schemas/CaseArtifact"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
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
        is_malicous:
          type: boolean
          description: Indicates if the artifact is malicous
        is_manual:
          type: boolean
          description: Indicates if the artifact is manual
        is_process:
          type: boolean
          description: Indicates if the artifact is related_to_process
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

