# Cases

Path: Cortex XSIAM APIs > Cases APIs > Cases
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cases-apis/cases
Part: 4 of 5
## Retrieve case timeline records

> Retrieve the timeline records for a specific case. Supports filtering, sorting, and pagination. Returns flat timeline records (no clustering).\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/timeline/{case-id}/":
    post:
      summary: Retrieve case timeline records
      tags:
      - Cases
      operationId: getCaseTimeline
      description: |-
        Retrieve the timeline records for a specific case. Supports filtering, sorting, and pagination. Returns flat timeline records (no clustering).

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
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
      - schema:
          type: string
        name: case-id
        description: Numeric ID of the case
        in: path
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: Request parameters used to filter, sort, and paginate case timeline records.
                  properties:
                    filters:
                      type: array
                      description: Filter conditions to limit the timeline records returned in the response. You can specify one or more filters.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - record_type
                            - record_subtype
                            - record_name
                            - source
                            - source_id
                            - record_id
                            - occurred_at
                            - creation_time
                            - is_evidence
                            - evidence_comment
                            - evidence_flag_time
                            - evidence_flag_by
                            - tags
                            - timelines
                            description: Specifies the timeline record field to filter. See the [Case timeline record filter fields and operators](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cases-apis/cases-papi-tables#case-timeline-record-filter-fields-and-operators) section for details on the available fields and their supported operators.
                          operator:
                            type: string
                            enum:
                            - in
                            - nin
                            - eq
                            - neq
                            - gte
                            - lte
                            - contains
                            - not_contains
                            description: comparison operator to apply to the selected field. The available operators depend on the field type.
                          value:
                            description: value to use when applying the filter condition. The API accepts single values or arrays of values depending on the selected field and operator.
                            oneOf:
                            - type: array
                              items:
                                type: string
                            - type: integer
                            - type: string
                            - type: boolean
                    search_from:
                      type: integer
                      description: Zero-based index of the first record to return. This is a record offset, not a page number. For example, set `search_from` = 100 to start returning records from the 101st record.
                      default: 0
                    search_to:
                      type: integer
                      description: Zero-based index where the result set ends (exclusive). This is a record offset, not a page number. For example, set `search_to` = 200 to return records up to, but not including, the 201st record.
                      default: 100
                    sort:
                      type: object
                      description: Sorting options for the returned timeline records.
                      properties:
                        field:
                          type: string
                          enum:
                          - occurred_at
                          - creation_time
                          - record_type
                          - record_subtype
                          - record_name
                          - source
                          - source_id
                          - is_evidence
                          - evidence_comment
                          - evidence_flag_time
                          - evidence_flag_by
                          description: Timeline record field to use for sorting
                        keyword:
                          description: Sort direction for the selected field. (ascending or descending). Defaults to `desc`.
                          type: string
                          enum:
                          - asc
                          - dsc
      responses:
        '200':
          description: OK. Request Successful.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: Timeline query response data and metadata.
                    properties:
                      DATA:
                        type: array
                        description: List of timeline records matching the specified filters, sorting, and pagination parameters.
                        items:
                          type: object
                          properties:
                            record_id:
                              type: string
                              description: Unique identifier of the timeline record.
                            record_name:
                              type: string
                              description: Display name / title of the record
                            description:
                              type: string
                              description: Description of the record.
                              nullable: true
                            record_type:
                              type: string
                              description: High-level category of the timeline record. Possible values include `Detection`, `Response`, `Case activity`, `Automation`, and `System update`.
                            record_subtype:
                              type: string
                              description: Specific event type within the record category.
                              nullable: true
                            timelines:
                              type: array
                              description: Timeline labels associated with the record.
                              items:
                                type: string
                            tags:
                              type: array
                              description: Tags associated with the timeline record.
                              items:
                                type: string
                            source:
                              type: string
                              description: Origin of the record
                            source_id:
                              type: string
                              description: Identifier of the entity that generated the record.
                              nullable: true
                            creation_time:
                              type: integer
                              description: Timestamp when the record was created, in epoch milliseconds.
                              nullable: true
                            occurred_at:
                              type: integer
                              description: Timestamp when the event occurred, in epoch milliseconds.
                            is_evidence:
                              type: boolean
                              description: Indicates whether the record is marked as evidence.
                            evidence_title:
                              type: string
                              description: Title assigned to the evidence record, if applicable.
                              nullable: true
                            evidence_comment:
                              type: string
                              description: Comment associated with the evidence.
                              nullable: true
                            evidence_flag_time:
                              type: integer
                              description: Timestamp when the record was marked as evidence, in epoch milliseconds.
                              nullable: true
                            evidence_flag_by:
                              type: string
                              description: User or entity that marked the record as evidence.
                              nullable: true
                            attachments:
                              type: array
                              description: Files or attachments associated with the timeline record.
                              nullable: true
                              items:
                                type: object
                                properties:
                                  filename:
                                    type: string
                                    description: Name of the attached file.
                            query_execution_id:
                              type: string
                              description: Associated XQL query execution id, if any
                              nullable: true
                      FILTER_COUNT:
                        type: integer
                        description: Number of timeline records returned in the current response after applying filters and pagination.
                      TOTAL_COUNT:
                        type: integer
                        description: Total number of timeline records matching the applied filters before pagination is applied.
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: 'Unauthorized. '
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP response code.
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              description: Additional information describing the error.
              nullable: true
```

## Add a case timeline record

> Adds a manual timeline record to the specified case. The API automatically sets the `source` field to `API Key` and the `source_id` field to the ID of the API key used for the request.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.

```yaml
paths:
  "/public_api/v1/case/timeline/{case-id}/add_record/":
    post:
      summary: Add a case timeline record
      tags:
      - Cases
      operationId: addCaseTimelineRecord
      description: |-
        Adds a manual timeline record to the specified case. The API automatically sets the `source` field to `API Key` and the `source_id` field to the ID of the API key used for the request.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM or Cortex XSIAM Enterprise Plus.
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        required: true
        description: "{api_key}"
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        required: true
        description: "{api_key_id}"
      - schema:
          type: string
        name: case-id
        description: Numeric ID of the case
        in: path
        required: true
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
                  - record_type
                  - record_name
                  - occurred_at
                  properties:
                    record_type:
                      type: string
                      enum:
                      - Case activity
                      - Detection
                      - Response
                      description: High-level category of the timeline record.
                    record_name:
                      type: string
                      description: Name of the timeline record.
                    occurred_at:
                      type: integer
                      format: int64
                      description: Timestamp when the timeline event occurred, in epoch milliseconds.
                    description:
                      type: string
                      description: Description of the timeline record.
                    is_evidence:
                      type: boolean
                      description: Specifies whether to mark the timeline record as evidence.
                    evidence_comment:
                      type: string
                      description: Comment to associate with the evidence record. Use this field when `is_evidence` is set to `true`.
                    tags:
                      type: array
                      description: Tags to associate with the timeline record.
                      items:
                        type: string
                    timelines:
                      type: array
                      description: Timelines to associate with the timeline record.
                      items:
                        type: string
      responses:
        '200':
          description: OK. The timeline record was created successfully.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      record_id:
                        type: string
                        description: Unique identifier of the created timeline record.
                      case_id:
                        type: integer
                        description: Identifier of the case to which the timeline record was added.
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP response code.
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              description: Additional information describing the error.
              nullable: true
```

