# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 3 of 11
## The NormalizedFields object

```yaml
components:
  schemas:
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
```

## The GetDataRequest object

```yaml
components:
  schemas:
    GetDataRequest:
      type: object
      description: Request body containing pagination, sorting, and filtering parameters.
      additionalProperties: false
      properties:
        search_from:
          type: integer
          minimum: 0
          default: 0
          description: Starting index for pagination (zero-based). Defines the offset from which to begin returning results.
        search_to:
          type: integer
          minimum: 1
          maximum: 100
          default: 100
          description: Ending index for pagination (exclusive). Defines the maximum number of results to return (`search_to` - `search_from`). The maximum allowed value is <=100. Requests exceeding this limit will return a 400 error.
        sort:
          "$ref": "#/components/schemas/SortingRequest"
        filters:
          type: array
          description: Array of filter conditions to apply. Multiple filters are combined with either `AND` or `OR` logic.
          items:
            "$ref": "#/components/schemas/FilterRequest"
    SortingRequest:
      type: object
      description: Sorting criteria for query results.
      additionalProperties: false
      required:
      - field
      - keyword
      properties:
        field:
          type: string
          minLength: 1
          description: |-
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        keyword:
          type: string
          enum:
          - asc
          - desc
          description: Determines the sort order.
    FilterRequest:
      type: object
      description: Filter condition to apply to the query
      additionalProperties: false
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          minLength: 1
          description: |
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        operator:
          type: string
          minLength: 1
          description: |
            Comparison operator to use for filtering.
            **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
          enum:
          - eq
          - neq
          - contains
          - not_contains
        value:
          description: "The value to compare against. Type should match the field type.\nCan be a string or number depending on the operator.\n**Examples:**\n* If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed`\n* If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux`\n* If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm` "
          oneOf:
          - type: string
            nullable: true
          - type: integer
            nullable: true
```

## The SortingRequest object

```yaml
components:
  schemas:
    SortingRequest:
      type: object
      description: Sorting criteria for query results.
      additionalProperties: false
      required:
      - field
      - keyword
      properties:
        field:
          type: string
          minLength: 1
          description: |-
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        keyword:
          type: string
          enum:
          - asc
          - desc
          description: Determines the sort order.
```

## The FilterRequest object

```yaml
components:
  schemas:
    FilterRequest:
      type: object
      description: Filter condition to apply to the query
      additionalProperties: false
      required:
      - field
      - operator
      - value
      properties:
        field:
          type: string
          minLength: 1
          description: |
            The field name to filter on. Available fields include:
            - `distribution_id`
            - `name`
            - `description`
            - `package_type`
            - `platform`
            - `agent_version`
            - `status`
        operator:
          type: string
          minLength: 1
          description: |
            Comparison operator to use for filtering.
            **Note:** The `package_type`, `platform`, and `status` fields are **enum** types and therefore do not support the `contains` or `not_contains` filter operators.
          enum:
          - eq
          - neq
          - contains
          - not_contains
        value:
          description: "The value to compare against. Type should match the field type.\nCan be a string or number depending on the operator.\n**Examples:**\n* If the `field` is `status`, the `value` can be `completed`, `in_progress`, or `failed`\n* If the `field` is `platform`, the `value` can be a string such as `windows`, `macos`, `ios`, `serverless`, or `linux`\n* If the `field` is `package_type`, the `value` can be `standalone`, `kubernetes`, `upgrade`, or `helm` "
          oneOf:
          - type: string
            nullable: true
          - type: integer
            nullable: true
```

## The PublicGetDataResponse object

```yaml
components:
  schemas:
    PublicGetDataResponse:
      type: object
      description: Response object containing the list of distributions and metadata
      required:
      - reply
      properties:
        reply:
          type: object
          description: Container object for the response data
          properties:
            data:
              type: array
              description: Array of distribution objects matching the filter criteria
              items:
                "$ref": "#/components/schemas/Distribution"
            filter_count:
              type: integer
              description: Number of distributions returned in the current response after applying filters.
            total_count:
              type: integer
              description: Total number of distributions available in the system without filters.
    Distribution:
      type: object
      description: Represents an agent distribution package/installer
      properties:
        distribution_id:
          type: string
          description: Unique identifier for the distribution
        name:
          type: string
          description: Human-readable name of the distribution
        description:
          type: string
          description: Detailed description of the distribution, its features, or release notes
          nullable: true
        package_type:
          type: string
          description: Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
          enum:
          - standalone
          - upgrade
          - kubernetes
          - helm
          - ecs_fargate
          - serverless
          - tanzu
          -
          nullable: true
        platform:
          type: string
          description: Target operating system or platform
        agent_version:
          type: string
          description: Version number of the agent in semantic versioning format
        status:
          type: string
          description: Current lifecycle status of the distribution.
          enum:
          - completed
          - in_progress
          - failed
          -
          nullable: true
        tags:
          type: array
          description: Array of tags for categorization and filtering
          items:
            type: string
        eol_time:
          type: integer
          format: int64
          description: Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
          nullable: true
        created_by:
          type: string
          description: Name of the user or API Key ID that created the distribution.
          nullable: true
        creation_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was created.
        modification_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was modified.
          nullable: true
        supported_packages:
          type: array
          description: List of package formats supported by this distribution
          items:
            type: string
        agent_type:
          type: string
          description: Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
          enum:
          - standard
          - targeted
          - cloud_optimized
          -
          nullable: true
```

## The Distribution object

```yaml
components:
  schemas:
    Distribution:
      type: object
      description: Represents an agent distribution package/installer
      properties:
        distribution_id:
          type: string
          description: Unique identifier for the distribution
        name:
          type: string
          description: Human-readable name of the distribution
        description:
          type: string
          description: Detailed description of the distribution, its features, or release notes
          nullable: true
        package_type:
          type: string
          description: Type of installation package. Returns `null` for package type with no mapping (for example, `caas_embedded`).
          enum:
          - standalone
          - upgrade
          - kubernetes
          - helm
          - ecs_fargate
          - serverless
          - tanzu
          -
          nullable: true
        platform:
          type: string
          description: Target operating system or platform
        agent_version:
          type: string
          description: Version number of the agent in semantic versioning format
        status:
          type: string
          description: Current lifecycle status of the distribution.
          enum:
          - completed
          - in_progress
          - failed
          -
          nullable: true
        tags:
          type: array
          description: Array of tags for categorization and filtering
          items:
            type: string
        eol_time:
          type: integer
          format: int64
          description: Unix timestamp in milliseconds (UTC) indicating the date and time when the resource reaches End-of-Life (EOL).
          nullable: true
        created_by:
          type: string
          description: Name of the user or API Key ID that created the distribution.
          nullable: true
        creation_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was created.
        modification_time:
          type: integer
          description: Unix timestamp (milliseconds) when the distribution was modified.
          nullable: true
        supported_packages:
          type: array
          description: List of package formats supported by this distribution
          items:
            type: string
        agent_type:
          type: string
          description: Specifies the type of agent package associated with the distribution. Defaults to `standard` if `agent_type` is omitted or set to `null` during distribution creation.
          enum:
          - standard
          - targeted
          - cloud_optimized
          -
          nullable: true
```

## The DistributionName object

```yaml
components:
  schemas:
    DistributionName:
      type: string
      minLength: 1
      maxLength: 100
      description: The name of the installation package.
```

## The EndpointTags object

```yaml
components:
  schemas:
    EndpointTags:
      type: array
      description: List of endpoint tags to associate with the distribution package. Tags must already exist in the system.
      items:
        type: string
        minLength: 1
        maxLength: 64
        description: Must not be empty, whitespace-only, or contain control characters.
```

## The Proxy object

```yaml
components:
  schemas:
    Proxy:
      type: string
      description: Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
```

