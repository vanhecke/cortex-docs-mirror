# Endpoint Management

Path: Cortex Cloud APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/endpoint-management
Part: 3 of 19
## Create a distribution

> Create a new agent installation package. This is an async call that returns the distribution ID; it does not mean that the creation succeeded. To confirm the package has been created, check the status of the distribution by running the **Get Distribution Status** API.\
> \
> **Required role**: Any role with the **Agent Installations** set to **View/Edit** (`agent_installations_action`).\
> \
> **Required License**: Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/distributions/create":
    post:
      tags:
      - Endpoint Management
      operationId: createDistribution
      summary: Create a distribution
      description: |-
        Create a new agent installation package. This is an async call that returns the distribution ID; it does not mean that the creation succeeded. To confirm the package has been created, check the status of the distribution by running the **Get Distribution Status** API.

        **Required role**: Any role with the **Agent Installations** set to **View/Edit** (`agent_installations_action`).

        **Required License**: Cortex Cloud Runtime Security. In Cortex Cloud Posture Security, you need the Cortex Cloud Runtime Security add-on.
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
                  oneOf:
                  - "$ref": "#/components/schemas/CreateInstallerDistributionRequest"
                  - "$ref": "#/components/schemas/CreateDeploymentDistributionRequest"
      responses:
        '200':
          description: OK. Distribution creation started.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      distribution_id:
                        type: string
                        description: ID (32-char hex GUID) of the new distribution.
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized. Missing or invalid API key.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: License error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. API key lacks the required permission.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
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
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

