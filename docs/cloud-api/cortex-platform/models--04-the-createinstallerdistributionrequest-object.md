# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
Part: 4 of 11
## The CreateInstallerDistributionRequest object

```yaml
components:
  schemas:
    CreateInstallerDistributionRequest:
      title: Installer distribution
      type: object
      required:
      - name
      - package_type
      - platform
      properties:
        name:
          "$ref": "#/components/schemas/DistributionName"
        package_type:
          type: string
          enum:
          - standalone
          - ecs_fargate
          - serverless
          - caas_embedded
          - tanzu
          description: |-
            Select the deployment method for your environment. Each JSON object must contain one of the following keywords:

            - `standalone`: Install the agent directly on Windows, Linux, macOS or mobile devices. When using this, you must include the platform field with one of the following values: `windows`, `linux`, `macos`, `android`, or `ios`
            - `ecs_fargate`: Deploy the agent on Amazon ECS clusters with EC2 launch types.
            - `serverless`: Create a serverless distribution. When using this, you must include the yaml_preferences field with the following properties: `runtime` (Node.js or python), `deployment_type` (embedded or layers), `cloud_provider` (aws), and `restrictions_profile` (Serverless restrictions profile ID).
            - `caas_embedded`: Deploy the agent in CaaS environments. When using this, you must specify the `config_file` (for example, dockerfile content)
            - `tanzu`: Deploy the agent on Tanzu TAS Diego Cells

            **Notes:**
            - When `agent_type` is `targeted`, only the `standalone` package type is supported.
            - When `agent_type` is `cloud_optimized`, the `standalone`, `kubernetes`, and `helm` package types are supported.
            - When `agent_type` is `standard`, all package types are supported.
        platform:
          type: string
          enum:
          - windows
          - linux
          - macos
          - android
          - ios
          - caas
          - serverless
          description: |-
            Case-insensitive. `serverless` is available only when serverless support is enabled on the tenant.

            **Note:**

            - The `targeted` agent type supports `windows`, `macos`, and `linux` platforms.
            - The `cloud_optimized` agent type supports only `linux` platform.
        agent_version:
          type: string
          description: "Specifies the agent version to use for the distribution.\n- The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. \n- Required for all platforms except `android` and `ios`. \n- For `ecs_fargate` and `caas_embedded` package type, the specified version must meet the tenant's minimum CaaS agent version requirement. \n- Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values."
        description:
          type: string
          description: Description for the distribution package.
        endpoint_tags:
          "$ref": "#/components/schemas/EndpointTags"
        agent_type:
          "$ref": "#/components/schemas/AgentType"
        yaml_preferences:
          type: object
          description: Required for `ecs_fargate` and `caas_embedded`; ignored otherwise.
          required:
          - config_file
          properties:
            config_file:
              type: string
              description: Container task definition or config file content. Validated per package type.
            proxy:
              type: array
              items:
                "$ref": "#/components/schemas/Proxy"
        preferences:
          type: object
          description: 'Package-specific preferences (for example, serverless: `cloud_provider`, `runtime`, `deployment_type`, `module_type`).'
    DistributionName:
      type: string
      minLength: 1
      maxLength: 100
      description: The name of the installation package.
    EndpointTags:
      type: array
      description: List of endpoint tags to associate with the distribution package. Tags must already exist in the system.
      items:
        type: string
        minLength: 1
        maxLength: 64
        description: Must not be empty, whitespace-only, or contain control characters.
    AgentType:
      type: string
      description: "Optional. When provided, returns only modules supported by that agent type.\n\n- `standard`: Returns the full-featured modules supported by the agent.\n- `targeted`: Returns the modules supported by the Targeted agent type\n- `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only).\n \nNote: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.\n"
      enum:
      - targeted
      - cloud_optimized
      - standard
    Proxy:
      type: string
      description: Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
```

## The CreateDeploymentDistributionRequest object

```yaml
components:
  schemas:
    CreateDeploymentDistributionRequest:
      title: Deployment distribution
      type: object
      additionalProperties: false
      required:
      - name
      - package_type
      - agent_version
      - deployment_platform
      - default_namespace
      properties:
        name:
          "$ref": "#/components/schemas/DistributionName"
        package_type:
          type: string
          enum:
          - kubernetes
          - helm
          description: Select the deployment method for your environment.
        agent_version:
          type: string
          description: Specifies the container agent version to use for the distribution. The minimum supported agent version for `targeted` and `cloud_optimized` agent types is 9.4.0. An explicit `agent_version` is required for these agent types; omitting the field or setting it to `latest` results in a 400 error. Use the `/public_api/v1/distributions/get_versions` endpoint to retrieve valid values.
        description:
          type: string
          maxLength: 255
          description: Description for the distribution package.
        endpoint_tags:
          "$ref": "#/components/schemas/EndpointTags"
        agent_type:
          allOf:
          - "$ref": "#/components/schemas/AgentType"
          nullable: true
        deployment_platform:
          type: string
          enum:
          - standard
          - openshift
          - gcos
          - bottlerocket
          - gke_autopilot
          description: "Specifies the deployment platform for the distribution.\n- **Limitations:**\n  - For `kubernetes` and `helm` package types, `gke_autopilot` is not supported for non-standard agent types. For example, `cloud_optimized` with `gke_autopilot` results in error. \n  - `openshift`, `gcos`, and `bottlerocket` are only supported for `cloud_optimized` agent type."
        default_namespace:
          type: string
          minLength: 2
          maxLength: 63
          pattern: "^[a-z][a-z0-9-]*[a-z]$"
          description: Kubernetes namespace the agent is deployed to.
        node_selector:
          type: object
          description: 'Kubernetes node selector. Keys: `[prefix/]name` (max 317 chars); values: max 63 chars, alphanumeric with `-_.` inside.'
          additionalProperties:
            type: string
            maxLength: 63
            pattern: "^([a-zA-Z0-9]([a-zA-Z0-9\\-_.]*[a-zA-Z0-9]))?$"
        proxy:
          type: array
          items:
            "$ref": "#/components/schemas/Proxy"
        cluster_name:
          type: string
          maxLength: 63
          pattern: "^[a-z0-9]([a-z0-9-]*[a-z0-9])?$"
        run_on_master_node:
          type: boolean
          description: "Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. \nMust not be specified for the `helm` or `gke_autopilot`."
        run_on_all_nodes:
          type: boolean
          description: "Required for `kubernetes` unless `deployment_platform` is set to `gke_autopilot`. \nMust not be specified for the `helm` or `gke_autopilot`. \nCannot be `true` when `run_on_master_node` is `false`."
    DistributionName:
      type: string
      minLength: 1
      maxLength: 100
      description: The name of the installation package.
    EndpointTags:
      type: array
      description: List of endpoint tags to associate with the distribution package. Tags must already exist in the system.
      items:
        type: string
        minLength: 1
        maxLength: 64
        description: Must not be empty, whitespace-only, or contain control characters.
    AgentType:
      type: string
      description: "Optional. When provided, returns only modules supported by that agent type.\n\n- `standard`: Returns the full-featured modules supported by the agent.\n- `targeted`: Returns the modules supported by the Targeted agent type\n- `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only).\n \nNote: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.\n"
      enum:
      - targeted
      - cloud_optimized
      - standard
    Proxy:
      type: string
      description: Proxy address as `host:port`, `ipv4:port` or `[ipv6]:port`.
```

## The Artifact object

```yaml
components:
  schemas:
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
          description: Indicates if the artifact is related_to_process
        low_confidence:
          type: boolean
          description: Indicates the artifact confidence
        type:
          type: string
          description: Type of the artifact
```

## The AndFilterForGroups object

```yaml
components:
  schemas:
    AndFilterForGroups:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    FilterConditionForGroups:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The Asset Group field you want to filter. Field names are case-insensitive.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          - IS
          - IS_NOT
          - LIKE_ANY
          - NOT_LIKE_ANY
          - JSON_SEARCH
          - CONTAINS_IN_LIST
          - NOT_CONTAINS_IN_LIST
          - ARRAY_LEN_EQ
          - ARRAY_LEN_NEQ
          - ARRAY_CONTAINS_NUMBERS
          - JSON_EQ
          - JSON_NEQ
          - JSON_WILDCARD
          - JSON_WILDCARD_NOT
          - JSON_GT
          - JSON_LT
          - JSON_GTE
          - JSON_LTE
          - JSON_CONTAINS
          - JSON_CONTAINS_NOT
          - JSON_ARRAY_CONTAINS
          - JSON_ARRAY_CONTAINS_NOT
          - JSON_ARRAY_NOT_CONTAINED_IN
          - JSON_IS_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    OrFilterForGroups:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
```

## The OrFilterForGroups object

```yaml
components:
  schemas:
    OrFilterForGroups:
      required:
      - OR
      type: object
      properties:
        OR:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
    FilterConditionForGroups:
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: The Asset Group field you want to filter. Field names are case-insensitive.
        SEARCH_TYPE:
          type: string
          enum:
          - EQ
          - NEQ
          - GT
          - LT
          - GTE
          - LTE
          - IN
          - NIN
          - RLIKE
          - NRLIKE
          - WILDCARD
          - WILDCARD_NOT
          - CONTAINS
          - NCONTAINS
          - IP_MATCH
          - NIP_MATCH
          - ARRAY_CONTAINS
          - ARRAY_NOT_CONTAINS
          - IS_EMPTY
          - NIS_EMPTY
          - REGEX
          - REGEX_NOT
          - IPLIST_MATCH
          - NLISTIP_MATCH
          - INCIDR
          - NINCIDR
          - INCIDR6
          - NINCIDR6
          - RANGE
          - RELATIVE_TIMESTAMP
          - JSON_IS_NOT_EMPTY
          - IS
          - IS_NOT
          - LIKE_ANY
          - NOT_LIKE_ANY
          - JSON_SEARCH
          - CONTAINS_IN_LIST
          - NOT_CONTAINS_IN_LIST
          - ARRAY_LEN_EQ
          - ARRAY_LEN_NEQ
          - ARRAY_CONTAINS_NUMBERS
          - JSON_EQ
          - JSON_NEQ
          - JSON_WILDCARD
          - JSON_WILDCARD_NOT
          - JSON_GT
          - JSON_LT
          - JSON_GTE
          - JSON_LTE
          - JSON_CONTAINS
          - JSON_CONTAINS_NOT
          - JSON_ARRAY_CONTAINS
          - JSON_ARRAY_CONTAINS_NOT
          - JSON_ARRAY_NOT_CONTAINED_IN
          - JSON_IS_EMPTY
          description: The operator to apply to the `SEARCH_FIELD`. It defines how the `SEARCH_VALUE` is used to evaluate the `SEARCH_FIELD`. Operators are case-insensitive.
        SEARCH_VALUE:
          oneOf:
          - type: string
          - type: boolean
          - type: integer
          - type: object
          description: The value that the `SEARCH_FIELD` is compared to, based on the `SEARCH_TYPE` operator. `SEARCH_VALUE` is required in every condition, including for `IS_EMPTY` and `NIS_EMPTY`.
    AndFilterForGroups:
      required:
      - AND
      type: object
      properties:
        AND:
          type: array
          description: A list of filter conditions and nested `AND`/`OR` filter groups. Groups can be nested to any depth.
          items:
            anyOf:
            - "$ref": "#/components/schemas/FilterConditionForGroups"
            - "$ref": "#/components/schemas/AndFilterForGroups"
            - "$ref": "#/components/schemas/OrFilterForGroups"
```

