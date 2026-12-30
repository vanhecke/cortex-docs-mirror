# Issues

Path: Cortex AgentiX APIs > Cortex Agentix > Issues
Source: https://cortex-docs.paloaltonetworks.com/agentix-api/cortex-agentix/issues
Part: 2 of 5
## Create a new issue

> This endpoint allows users to create a new issue by providing the necessary details. \
> **Users can only create one issue at a time.**\
> - The request must include the following required fields:\
>   - `name`\
>   - `description`\
>   - `observation_time`\
>   - `domain`\
>   - `category`

```yaml
paths:
  "/public_api/v1/issue":
    post:
      tags:
      - Issues
      summary: Create a new issue
      description: "This endpoint allows users to create a new issue by providing the necessary details. \n**Users can only create one issue at a time.**\n- The request must include the following required fields:\n  - `name`\n  - `description`\n  - `observation_time`\n  - `domain`\n  - `category`\n"
      operationId: createIssue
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
                    issue:
                      "$ref": "#/components/schemas/CreateIssue"
      responses:
        '202':
          description: Issue created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  external_id:
                    type: string
                  detection_method:
                    type: string
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '500':
          "$ref": "#/components/responses/InternalError"
components:
  schemas:
    CreateIssue:
      type: object
      properties:
        owner:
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
        category:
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
        extended_description:
          type: string
        impact:
          type: string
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
        severity:
          type: string
          enum:
          - INFO
          - LOW
          - MEDIUM
          - HIGH
          - CRITICAL
        normalized_fields:
          "$ref": "#/components/schemas/NormalizedFields"
        custom_fields:
          type: object
      required:
      - name
      - description
      - observation_time
      - domain
      - category
      - severity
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

