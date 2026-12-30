# Issues

Path: Cortex AgentiX APIs > Cortex Agentix > Issues
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/issues
Part: 3 of 5
## Retrieve issues based on filters

> This endpoint retrieves a list of issues that match the specified filter criteria. It supports filtering by `issue_id`, `external_id`, `detection_method`, `domain`, `source`, `severity`, and `_insert_time`, along with sorting and pagination.\
> \
> Request Body:\
> - `request_data`: Object containing filter criteria\
>   - `filters`: Array of filter objects\
>     - `field`: String (enum: 'issue_id', 'external_id', 'detection_method', 'domain', 'severity', '_insert_time', 'status')\
>     - `operator`: String (enum: 'in', 'gte', 'lte')\
>     - `value`: Array of integers/strings or single integer\
> - `search_from`: Integer (default: 0) - Starting index for pagination\
> - `search_to`: Integer (default: 100) - Ending index for pagination\
> - `sort`: Object for sorting results\
>   - `field`: String (enum: '_insert_time', 'severity', 'issue_id')\
>   - `keyword`: String (enum: 'asc', 'desc') - Sort order\
> - `include_fields`: Array of strings (enum: 'normalized_fields', 'custom_fields', default: []) - Fields to include in response

```yaml
paths:
  "/public_api/v1/issue/search":
    post:
      tags:
      - Issues
      summary: Retrieve issues based on filters
      description: |
        This endpoint retrieves a list of issues that match the specified filter criteria. It supports filtering by `issue_id`, `external_id`, `detection_method`, `domain`, `source`, `severity`, and `_insert_time`, along with sorting and pagination.

        Request Body:
        - `request_data`: Object containing filter criteria
          - `filters`: Array of filter objects
            - `field`: String (enum: 'issue_id', 'external_id', 'detection_method', 'domain', 'severity', '_insert_time', 'status')
            - `operator`: String (enum: 'in', 'gte', 'lte')
            - `value`: Array of integers/strings or single integer
        - `search_from`: Integer (default: 0) - Starting index for pagination
        - `search_to`: Integer (default: 100) - Ending index for pagination
        - `sort`: Object for sorting results
          - `field`: String (enum: '_insert_time', 'severity', 'issue_id')
          - `keyword`: String (enum: 'asc', 'desc') - Sort order
        - `include_fields`: Array of strings (enum: 'normalized_fields', 'custom_fields', default: []) - Fields to include in response
      operationId: getIssues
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
                            - issue_id
                            - external_id
                            - detection_method
                            - domain
                            - severity
                            - _insert_time
                            - status
                            description: Specifies the field to filter issues by.
                          operator:
                            type: string
                            enum:
                            - in
                            - gte
                            - lte
                            description: Comparison operator to use with the filter.
                          value:
                            description: Value(s) for filtering the issues.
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
                    search_to:
                      type: integer
                      description: Ending index for pagination.
                    sort:
                      type: object
                      properties:
                        field:
                          type: string
                          enum:
                          - id
                          - severity
                          - observation_time
                        keyword:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: Sort order (ascending or descending).
                    include_fields:
                      type: array
                      description: |
                        A list of fields to include in the response.
                        - `normalized_fields`: Includes normalized fields in the response.
                        - `custom_fields`: Includes custom user-defined fields in the response.
                        - By default these fields will not be part of response payload.
                      items:
                        type: string
                        enum:
                        - normalized_fields
                        - custom_fields
      responses:
        '200':
          description: Successful response with issues
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      total_count:
                        type: integer
                      result_count:
                        type: integer
                      issues:
                        type: array
                        items:
                          "$ref": "#/components/schemas/Issue"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    Issue:
      type: object
      properties:
        _insert_time:
          type: string
          format: date-time
        owner:
          type: string
        external_id:
          type: string
        name:
          type: string
        description:
          type: string
        observation_time:
          type: integer
          format: int64
        domain:
          type: string
        detection_method:
          type: string
        detection_rule_id:
          type: string
        category:
          type: string
        finding_ids:
          type: array
          items:
            type: string
        asset_ids:
          type: array
          items:
            type: string
        mitre_tactics:
          type: array
          items:
            type: string
        mitre_techniques:
          type: array
          items:
            type: string
        type:
          type: string
        remediation:
          type: string
        extended_description:
          type: string
        impact:
          type: string
        issue_id:
          type: integer
        last_modified:
          type: integer
          format: int64
        tags:
          type: array
          items:
            type: string
        is_excluded:
          type: boolean
        is_starred:
          type: boolean
        assigned_to:
          type: string
        assigned_to_pretty:
          type: string
        status:
          type: string
          enum:
          - New
          - In Progress
          - Resolved
        status_resolution_reason:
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
        status_resolution_comment:
          type: string
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        resolution_time:
          type: integer
          format: int64
        normalized_fields:
          "$ref": "#/components/schemas/NormalizedFields"
        custom_fields:
          type: object
    NormalizedFields:
      type: object
      properties:
        xdm.source.location.country:
          type: string
        xdm.source.ipv4:
          type: string
        xdm.source.host.ipv4_addresses:
          type: array
          items:
            type: string
        xdm.source.identity.username:
          type: string
        xdm.source.process.causality_id:
          type: string
        xdm.source.process.command_line:
          type: string
        xdm.source.process.executable.filename:
          type: string
        xdm.source.process.name:
          type: string
        xdm.source.process.executable.path:
          type: string
        xdm.source.process.executable.sha256:
          type: string
        xdm.source.host.hostname:
          type: string
        xdm.source.host.os_family:
          type: string
        xdm.source.agent.identifier:
          type: string
        xdm.source.agent.installation_id:
          type: string
        xdm.source.host.fqdn:
          type: string
        xdm.source.process.executable.signature_status:
          type: string
        xdm.target.file.filename:
          type: string
        xdm.target.module.filename:
          type: string
        xdm.target.file.sha256:
          type: string
        xdm.target.module.sha256:
          type: string
        xdm.target.process.command_line:
          type: string
        xdm.target.process.executable.sha256:
          type: string
        xdm.target.process.executable.signature_status:
          type: string
        xdm.target.process.executable.signer:
          type: array
          items:
            type: string
        xdm.target.process.executable.path:
          type: array
          items:
            type: string
        xdm.target.ipv4:
          type: array
          items:
            type: string
        xdm.target.host.ipv4_addresses:
          type: array
          items:
            type: string
        xdm.target.host.ipv6_addresses:
          type: array
          items:
            type: string
        xdm.target.ipv6:
          type: array
          items:
            type: string
        xdm.target.port:
          type: integer
        xdm.target.location.country:
          type: string
        xdm.target.host.hostname:
          type: string
        xdm.target.identity.username:
          type: string
        xdm.target.url:
          type: string
        xdm.target.process.executable.filename:
          type: string
        xdm.target.process.name:
          type: string
        xdm.target.agent.identifier:
          type: string
        xdm.target.registry.value:
          type: string
        xdm.target.registry.data:
          type: string
        xdm.target.registry.key:
          type: string
        xdm.email.attachment.sha256:
          type: string
        xdm.email.attachment.filename:
          type: string
        xdm.email.sender:
          type: string
        xdm.event.type:
          type: string
        xdm.cloud.provider:
          type: string
        xdm.cloud.project:
          type: string
        xdm.cloud.project_id:
          type: string
        xdm.cloud.region:
          type: string
        xdm.cloud.function.id:
          type: string
        xdm.cloud.function.name:
          type: string
        xdm.cloud.function.version:
          type: string
        xdm.cloud.function.request_id:
          type: string
        xdm.cloud.function.runtime:
          type: string
        xdm.observer.unique_identifier:
          type: string
        xdm.observer.type:
          type: string
        xdm.observer.sub_type:
          type: string
        xdm.observer.name:
          type: string
        xdm.vulnerability.cve_id:
          type: string
        xdm.vulnerability.severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        xdm.vulnerability.fix_versions:
          type: array
          items:
            type: string
        xdm.vulnerability.cve_risk_factors:
          type: array
          items:
            type: string
        xdm.vulnerability.cvss_score:
          type: number
          format: float
        xdm.vulnerability.cvss_vector:
          type: string
        xdm.software_package.version:
          type: string
        xdm.software_package.purl:
          type: string
        xdm.software_package.layer_id:
          type: string
        xdm.software_package.type:
          type: string
        xdm.software_package.installation_type:
          type: string
        xdm.software_package.package_manager:
          type: string
        xdm.software_package.dependency_type:
          type: string
        xdm.software_package.language:
          type: string
        xdm.malware.verdict:
          type: string
        xdm.malware.virus_total_link:
          type: string
        xdm.malware.layer_id:
          type: string
        xdm.secret.secret_type:
          type: string
        xdm.secret.unique_identifier:
          type: string
        xdm.secret.snippet:
          type: string
        xdm.secret.layer_id:
          type: string
        xdm.file.filename:
          type: string
        xdm.file.path:
          type: string
        xdm.file.sha256:
          type: string
        xdm.file.size:
          type: integer
        xdm.file.last_modified:
          type: integer
        xdm.file.metadata_change_time:
          type: integer
        xdm.file.owner_id:
          type: string
        xdm.file.owner_name:
          type: string
        xdm.file.group_id:
          type: string
        xdm.file.group_name:
          type: string
        xdm.file.permissions.owner:
          type: array
          items:
            type: string
        xdm.file.permissions.group:
          type: array
          items:
            type: string
        xdm.file.permissions.others:
          type: array
          items:
            type: string
        xdm.file.position.start.line:
          type: integer
        xdm.file.position.start.character:
          type: integer
        xdm.file.position.end.line:
          type: integer
        xdm.file.position.end.character:
          type: integer
        xdm.url:
          type: string
        xdm.domain:
          type: string
        xdm.application_protocol:
          type: string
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

## Update existing issue

> Update an existing issue in the system. **Users can only update one issue at a time.**  \
> - At least one of the following fields is **mandatory**:  \
>   - severity\
>   - status

```yaml
paths:
  "/public_api/v1/issue/{issue-id}":
    post:
      tags:
      - Issues
      summary: Update existing issue
      description: "Update an existing issue in the system. **Users can only update one issue at a time.**  \n- At least one of the following fields is **mandatory**:  \n  - severity\n  - status\n"
      operationId: updateIssue
      parameters:
      - name: issue-id
        in: path
        description: Numeric ID of the user to get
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
                      "$ref": "#/components/schemas/UpdateIssue"
      responses:
        '204':
          description: Issues updated successfully
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    UpdateIssue:
      type: object
      properties:
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        status:
          type: string
          enum:
          - New
          - In Progress
          - Resolved
        status_resolution_reason:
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
        status_resolution_comment:
          type: string
      required:
      - severity
      - status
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

