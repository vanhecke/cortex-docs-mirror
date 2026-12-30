# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 13 of 19
## Delete Legacy Exception Rules

> Deletes one or more legacy exception rules by their IDs.\
> \
> Use Get Legacy Exceptions endpoint to retrieve the `id` values of the exceptions you want to delete.

```yaml
paths:
  "/public_api/v1/legacy_exceptions/delete":
    post:
      summary: Delete Legacy Exception Rules
      operationId: delete_legacy_exceptions
      tags:
      - Endpoint Management
      description: |-
        Deletes one or more legacy exception rules by their IDs.

        Use [Get Legacy Exceptions](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/endpoint-management#post-public_api-v1-legacy_exceptions-fetch) endpoint to retrieve the `id` values of the exceptions you want to delete.
      parameters:
      - name: Authorization
        in: header
        required: true
        description: "{api_key}"
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: "{api_key_id}"
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  required:
                  - exception_ids
                  properties:
                    exception_ids:
                      type: array
                      description: List of legacy exception IDs to delete. Corresponds to the `id` field returned by the fetch API.
                      minItems: 1
                      items:
                        type: string
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: integer
                    description: The number of successfully deleted legacy exception rules.
```

## Get Prevention Profile Modules

> Retrieve a list of modules supported for a specific prevention profile type and platform.\
> \
> Use this endpoint to identify the available modules for the specified platform and prevention profile type. Review the returned module schemas to understand their properties, constraints, and configuration requirements. Use the module `id` and schemas to build valid request payloads for the **Add Prevention Profile** (`/public_api/v1/profiles/prevention/add/`) and **Edit Prevention Profile** (`/public_api/v1/profiles/prevention/edit`) endpoints.\
> \
> **Required role**: Any role with the Agent Profiles set to **View** (`profiles_view`).\
> \
> **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

```yaml
paths:
  "/public_api/v1/profiles/prevention/get_modules":
    post:
      summary: Get Prevention Profile Modules
      description: |-
        Retrieve a list of modules supported for a specific prevention profile type and platform.

        Use this endpoint to identify the available modules for the specified platform and prevention profile type. Review the returned module schemas to understand their properties, constraints, and configuration requirements. Use the module `id` and schemas to build valid request payloads for the **Add Prevention Profile** (`/public_api/v1/profiles/prevention/add/`) and **Edit Prevention Profile** (`/public_api/v1/profiles/prevention/edit`) endpoints.

        **Required role**: Any role with the Agent Profiles set to **View** (`profiles_view`).

        **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.
      operationId: get_prevention_modules
      tags:
      - Endpoint Management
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
                  "$ref": "#/components/schemas/GetModulesRequest"
      responses:
        '200':
          description: The modules available for the requested profile type, platform and agent type.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    items:
                      "$ref": "#/components/schemas/PublicModule"
        '400':
          description: Bad Request. Invalid Input.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '401':
          description: Unauthorized access.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '402':
          description: License error
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: Contains the license error response details returned by the API.
                    properties:
                      err_code:
                        type: integer
                        description: 'The error code identifying the specific error. '
                      err_msg:
                        type: string
                        description: Human-readable message describing the error.
components:
  schemas:
    GetModulesRequest:
      type: object
      required:
      - profile_type
      - platform
      properties:
        profile_type:
          "$ref": "#/components/schemas/ProfileType"
        platform:
          "$ref": "#/components/schemas/Platform"
        agent_type:
          "$ref": "#/components/schemas/AgentType"
    ProfileType:
      type: string
      description: The profile type.
      enum:
      - Exploit
      - Malware
      - Restrictions
      - Agent Settings
    Platform:
      type: string
      description: The operating system platform to which the profile applies.
      enum:
      - windows
      - linux
      - macos
      - android
      - ios
      - caas
    AgentType:
      type: string
      description: "Optional. When provided, returns only modules supported by that agent type.\n\n- `standard`: Returns the full-featured modules supported by the agent.\n- `targeted`: Returns the modules supported by the Targeted agent type\n- `cloud_optimized`: Returns the modules supported by the Cloud-optimized agent type (Linux only).\n \nNote: When `agent_type` is specified, the response includes only modules supported by the selected agent type. When omitted, the endpoint returns the `standard` module list, preserving the default behavior.\n"
      enum:
      - targeted
      - cloud_optimized
      - standard
    PublicModule:
      type: object
      properties:
        id:
          type: string
          description: Module ID, used as the key in the module maps on add / edit.
        profile_type:
          type: string
          description: The profile type this module belongs to.
        platform:
          type: string
          description: The platform this module is available on.
        pretty_name:
          type: string
          description: Human-readable display name for the module.
        agent_type:
          type: string
          enum:
          - standard
          - targeted
          - cloud_optimized
          description: |
            The agent type this module entry belongs to. `standard` when no `agent_type`
            was sent in the request.
        schema:
          type: object
          description: JSON schema that the module's settings must match. Defines properties, constraints, and requirements.
          additionalProperties: false
    ErrorReply:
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
              description: Additional context or specific reason for the error.
            err_extra:
              type: string
              description: The specific reason.
              nullable: true
```

## Add Prevention Profile

> Create a new prevention profile with specified configuration.\
> \
> **Request rules**:\
> \
> - At least one of `modules`, `targeted_modules`, `cloud_optimized_modules` is required.\
> - Each module map provided must include all modules available for that map, as returned by the `/public_api/v1/profiles/prevention/get_modules` API. If any modules are missing, the request fails, and the error response identifies the missing modules.\
> - A module the agent type does not support fails the request.\
> - Do not provide an empty map ({}). Omit the field if it is not needed.\
> - If an agent type is not specified, the profile is created using the tenant's default configuration for that agent type.\
> \
> **Required role**: Any role with the Agent Profiles set to **View**/ **Edit** (`profiles_action`).\
> \
> **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.

```yaml
paths:
  "/public_api/v1/profiles/prevention/add":
    post:
      summary: Add Prevention Profile
      description: |-
        Create a new prevention profile with specified configuration.

        **Request rules**:

        - At least one of `modules`, `targeted_modules`, `cloud_optimized_modules` is required.
        - Each module map provided must include all modules available for that map, as returned by the `/public_api/v1/profiles/prevention/get_modules` API. If any modules are missing, the request fails, and the error response identifies the missing modules.
        - A module the agent type does not support fails the request.
        - Do not provide an empty map ({}). Omit the field if it is not needed.
        - If an agent type is not specified, the profile is created using the tenant's default configuration for that agent type.

        **Required role**: Any role with the Agent Profiles set to **View**/ **Edit** (`profiles_action`).

        **Required License**: XSIAM Premium, XSIAM Enterprise Plus, or XSIAM Enterprise. Not available with the XSIAM NG (SIEM-only) license.
      operationId: add_prevention_profile
      tags:
      - Endpoint Management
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
                  "$ref": "#/components/schemas/AddProfileRequest"
      responses:
        '200':
          description: The ID of the new profile.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: integer
                    description: ID of the new profile.
        '400':
          description: Bad Request. Invalid Input.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '401':
          description: Unauthorized access.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorReply"
        '402':
          description: License errors
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: Contains the license error response details returned by the API. For example, `<license name>` license is required for this API
                    properties:
                      err_code:
                        type: integer
                        description: The error code identifying the specific error.
                      err_msg:
                        type: string
                        description: Human-readable message describing the error.
components:
  schemas:
    AddProfileRequest:
      type: object
      required:
      - name
      - profile_type
      - platform
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 600
          description: Profile name. Must be unique for the platform and profile type.
        profile_type:
          "$ref": "#/components/schemas/ProfileType"
        platform:
          "$ref": "#/components/schemas/Platform"
        description:
          type: string
          description: Optional profile description.
        modules:
          description: |
            Optional. Standard module settings. Must be complete when sent.
            If omitted, the tenant's default standard settings are used.
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
        targeted_modules:
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
          description: Targeted module settings. Must be complete when sent.
        cloud_optimized_modules:
          allOf:
          - "$ref": "#/components/schemas/ModuleMap"
          description: Cloud-Optimized module settings. Must be complete when sent.
    ProfileType:
      type: string
      description: The profile type.
      enum:
      - Exploit
      - Malware
      - Restrictions
      - Agent Settings
    Platform:
      type: string
      description: The operating system platform to which the profile applies.
      enum:
      - windows
      - linux
      - macos
      - android
      - ios
      - caas
    ModuleMap:
      type: object
      description: 'Module settings keyed by module ID. Each value must match that module''s `schema` from `get_modules`.

        '
      additionalProperties:
        type: object
    ErrorReply:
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
              description: Additional context or specific reason for the error.
            err_extra:
              type: string
              description: The specific reason.
              nullable: true
```

## Add Signer CN to Allowlist

```yaml
paths:
  "/public_api/v1/profiles/add_signer_cn_to_allowlist":
    post:
      summary: Add Signer CN to Allowlist
      description: Add one or more signer common names to the allowlist of a specific Windows malware prevention profile. This endpoint only works on Windows Malware profiles.
      operationId: add_signer_cn_to_allowlist
      tags:
      - Endpoint Management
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
                    profile_name:
                      type: string
                      maxLength: 600
                      description: The name of the Windows malware prevention profile. Cannot be 'Default'.
                    signers:
                      oneOf:
                      - type: string
                        maxLength: 600
                      - type: array
                        items:
                          type: string
                          maxLength: 600
                        maxItems: 1000
                      description: A single signer CN string or a list of signer CN strings to add. Total signers cap is 1000.
                  required:
                  - profile_name
                  - signers
              additionalProperties: false
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    nullable: true
        '400':
          description: Bad Request. Invalid Input.
        '401':
          description: Unauthorized access. User does not have the required license type to run this API.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
        '500':
          description: Internal Server Error.
```

