# Assessment Profiles

Path: Cortex Cloud APIs > Compliance Controls > Assessment Profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/assessment-profiles
Part: 2 of 3
## Get assessment profiles

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Retrieve compliance assessment profiles with optional filtering, sorting and pagination.\
> - The response is concatenated using AND condition (OR is not supported)\
> - The maximum result set size is >100\
> - Offset is the zero-based number of assessment profiles from the start of the result set\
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
    GetAssessmentProfilesRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          properties:
            filters:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentProfileFilter"
            sort:
              "$ref": "#/components/schemas/AssessmentProfileSortObject"
            search_from:
              type: integer
              minimum: 0
              default: 0
              description: 'Zero-based index of the first assessment profile to return. Use with `search_to` to page through results. For example, `search_from: 0` starts at the first assessment profile; `search_from: 50` skips the first 50.'
            search_to:
              type: integer
              minimum: 1
              default: 100
              description: 'Zero-based index marking the end of the page (exclusive). The response includes assessment profiles from `search_from` up to, but not including, `search_to`. For example, `search_from: 0` and `search_to: 50` returns the first 50 assessment profiles.'
    AssessmentProfileFilter:
      type: object
      properties:
        field:
          type: string
          description: |-
            Identifies the assessment profile field the filter should match. Filters are based on the following keywords:
            - `name`: Assessment profile name
            - `standard_name` : Standard name
            - `description`: Assessment profile description
            - `asset_group_name`: Asset Group name
            - `created_by`: Creator of the assessment profile
            - `modified_by`: Modifier of the assessment profile
            - `id`: Assessment profile ID
            - `report_type`: Report type
            - `standard_id`: Standard ID
            - `creation_time`: Assessment profile's creation time
            - `modification_time`: Assessment profile's modification time
            - `enabled`: Whether the assessment profile is enabled
            - `asset_group_id`: Asset Group ID
        operator:
          type: string
          description: |-
            Identifies the comparison operator you want to use for this filter. Valid keywords are:

            `eq` / `neq` / `contains` / `not_contains`

            - `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`: String

            `gte`, `lte`, `range`, `relative_timestamp`
            - `creation_time`, `modification_time`: Integer in timestamp epoch milliseconds

            `in`
            - `enabled`: valid values are `yes` or `no`

            `eq` / `neq`
            - `asset_group_id`: String
        value:
          oneOf:
          - type: string
            description: 'When the `field` value is one of the following, the `value` is type string: `name`, `standard_name`, `description`, `asset_group_name`, `created_by`, `modified_by`, `id`, `report_type`, `standard_id`, `asset_group_id`'
          - type: integer
            description: 'When the `field` value is one of the following, the `value` is type integer: `creation_time`, `modification_time`'
          - enum:
            - 'yes'
            - 'no'
            description: 'When the `field` value is one of the following, the `value` is type enum: `enabled`'
          description: Value that this filter must match. The contents of this field will differ depending on the assessment profile `field` that you specified for this filter
    AssessmentProfileSortObject:
      type: object
      properties:
        field:
          type: string
          enum:
          - name
          - category
          - subcategory
          - creation_time
          - created_by
          - modified_by
          - modified_ts
          - id
          - description
          - standard_name
          - standard_id
          - enabled
          - asset_group_name
          - modification_time
          - report_type
          default: creation_time
          description: Sort according to this field
        keyword:
          type: string
          enum:
          - asc
          - desc
          default: asc
          description: Sort in ascending (`asc`) or descending (`desc`) order
    AssessmentProfilesResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            total_count:
              type: integer
              description: Total number of records
            result_count:
              type: integer
              description: Number of records matching the filter + paging
            assessment_profiles:
              type: array
              items:
                "$ref": "#/components/schemas/AssessmentProfile"
    AssessmentProfile:
      type: object
      properties:
        id:
          type: string
          description: Assessment profile ID
        name:
          type: string
          description: Assessment profile name
        description:
          type: string
          description: Description of the assessment profile
        enabled:
          type: boolean
          description: Whether the assessment profile is enabled
        standard_id:
          type: string
          description: Standard ID
        standard_name:
          type: string
          description: Standard name
        asset_group_id:
          type: integer
          description: Asset Group ID
        asset_group_name:
          type: string
          description: Asset Group name
        report_type:
          type: string
          description: Report type
        report_targets:
          type: array
          items:
            type: string
            format: email
        evaluation_frequency:
          type: string
        creation_time:
          type: string
          format: date-time
          description: Assessment profile creation time
        modification_time:
          type: string
          format: date-time
          description: Assessment profile modification time
        created_by:
          type: string
          description: Assessment profile creator
        modified_by:
          type: string
          description: Assessment profile modified by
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
  "/public_api/v1/compliance/get_assessment_profiles":
    post:
      summary: Get assessment profiles
      description: |-
        An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.

        Retrieve compliance assessment profiles with optional filtering, sorting and pagination.
        - The response is concatenated using AND condition (OR is not supported)
        - The maximum result set size is >100
        - Offset is the zero-based number of assessment profiles from the start of the result set

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getAssessmentProfiles
      tags:
      - Assessment profiles
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetAssessmentProfilesRequest"
      responses:
        '200':
          description: Successfully retrieved assessment profiles
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AssessmentProfilesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Get assessment profile by ID

> An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.\
> \
> Get details of the assessment profile specified by its ID.\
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
    AssessmentProfileResponse:
      "$ref": "#/components/schemas/AssessmentProfile"
    AssessmentProfile:
      type: object
      properties:
        id:
          type: string
          description: Assessment profile ID
        name:
          type: string
          description: Assessment profile name
        description:
          type: string
          description: Description of the assessment profile
        enabled:
          type: boolean
          description: Whether the assessment profile is enabled
        standard_id:
          type: string
          description: Standard ID
        standard_name:
          type: string
          description: Standard name
        asset_group_id:
          type: integer
          description: Asset Group ID
        asset_group_name:
          type: string
          description: Asset Group name
        report_type:
          type: string
          description: Report type
        report_targets:
          type: array
          items:
            type: string
            format: email
        evaluation_frequency:
          type: string
        creation_time:
          type: string
          format: date-time
          description: Assessment profile creation time
        modification_time:
          type: string
          format: date-time
          description: Assessment profile modification time
        created_by:
          type: string
          description: Assessment profile creator
        modified_by:
          type: string
          description: Assessment profile modified by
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
    InternalServerError:
      description: Internal server error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/Error"
paths:
  "/public_api/v1/compliance/get_assessment_profile":
    post:
      summary: Get assessment profile by ID
      description: |-
        An assessment profile uses a standard to run scans on an asset group to check whether the assets adhere to the standard.

        Get details of the assessment profile specified by its ID.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      operationId: getAssessmentProfile
      tags:
      - Assessment profiles
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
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
          description: Successfully retrieved assessment profile
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AssessmentProfileResponse"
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

