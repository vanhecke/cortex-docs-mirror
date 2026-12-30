# Endpoint Management

Path: Cortex Cloud APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/endpoint-management
Part: 11 of 19
## Get endpoint security profiles

> Returns a list of endpoint security profiles of the requested type.\
> Optionally filters by a list of profile IDs.\
> \
> **Required permission:** `profiles_view`\
> \
> \
> **Notes**: \
> - File-Integrity-Monitoring (FIM) extension profiles are omitted when FIM is disabled for the profile's OS type.\
> - `is_in_user_scope` and `at_risk` are removed from every profile object before the response is returned.

```yaml
paths:
  "/public_api/v1/endpoints/get_profiles":
    post:
      summary: Get endpoint security profiles
      tags:
      - Endpoint Management
      - Profiles
      responses:
        '200':
          description: OK. Profiles retrieved successfully
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetProfilesResponse"
        '400':
          description: |
            Bad request. Possible causes:
            - `type` field is missing (`TypeIsMandatory`)
            - `type` value is not `prevention` or `extension` (`TypeNotSupported`)
            - `profile_ids` is provided but is not a list (`ProfileIDsMustBeAList`)
            - Any internal error during profile retrieval (`GeneralError`)
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                        description: HTTP-equivalent error code
                      err_msg:
                        type: string
                        description: Short error category string
                      err_extra:
                        type: string
                        description: Human-readable detail explaining the specific error
                        nullable: true
        '401':
          description: Unauthorized – missing or invalid API-key headers
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                        description: HTTP-equivalent error code
                      err_msg:
                        type: string
                        description: Short error category string
                      err_extra:
                        type: string
                        description: Human-readable detail explaining the specific error
                        nullable: true
        '403':
          description: |-
            Forbidden. Possible causes:

            - The API Key does not have the `profiles_view` permission
            - The feature flag `ALPHAFEATURES_PUBLIC_API_GET_POLICIES` is disabled
            - The tenant is a secondary HA replica
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                        description: HTTP-equivalent error code
                      err_msg:
                        type: string
                        description: Short error category string
                      err_extra:
                        type: string
                        description: Human-readable detail explaining the specific error
                        nullable: true
        '500':
          description: Internal Server Error
      operationId: getProfiles
      description: "Returns a list of endpoint security profiles of the requested type.\nOptionally filters by a list of profile IDs.\n\n**Required permission:** `profiles_view`\n\n\n**Notes**: \n- File-Integrity-Monitoring (FIM) extension profiles are omitted when FIM is disabled for the profile's OS type.\n- `is_in_user_scope` and `at_risk` are removed from every profile object before the response is returned."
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
        required: true
        name: x-xdr-auth-id
        description: "{api_key_id}"
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  "$ref": "#/components/schemas/GetProfilesRequestData"
components:
  schemas:
    GetProfilesResponse:
      title: GetProfilesResponse
      type: object
      description: Successful response envelope
      properties:
        reply:
          type: array
          description: List of matching profile objects.
          items:
            "$ref": "#/components/schemas/ProfileObject"
    ProfileObject:
      title: ProfileObject
      type: object
      description: |-
        A single endpoint security profile.

        **Note**: The fields `is_in_user_scope` and `at_risk` exist in the internal data model but are **always stripped** before the API response is returned and will never appear in the output.
      properties:
        id:
          type: integer
          format: int64
          description: Internal numeric profile ID
        uuid:
          type: string
          description: Globally unique profile identifier (UUID v4)
        name:
          type: string
          description: Human-readable profile name.
        type:
          type: string
          description: Target operating system
          enum:
          - AGENT_OS_WINDOWS
          - AGENT_OS_MAC
          - AGENT_OS_LINUX
          - AGENT_OS_ANDROID
          - AGENT_OS_IOS
          - AGENT_OS_CAAS_LINUX
          - AGENT_OS_SERVERLESS
        is_default:
          type: boolean
          description: Whether this is the system-managed default profile for its type and OS
        is_global:
          type: boolean
          description: Whether this profile is a global (cross-tenant) profile
        is_disabled:
          type: boolean
          description: Whether this profile is currently disabled
        associated_targets:
          type: array
          description: |
            Human-readable list of policy rule targets (endpoint groups, tags, and so on.) that reference this profile, rendered as UI-friendly strings.
            `null` when the profile is not referenced by any policy rule.
          items:
            type: string
            nullable: true
        usage_count:
          type: integer
          description: Number of policy rules that reference this profile
          format: int32
          nullable: true
        description:
          type: string
          description: Optional free-text description of the profile
          nullable: true
        created_by:
          type: string
          description: Internal identifier (email or system name) of the creator
          nullable: true
        created_by_pretty:
          type: string
          description: Display name of the creator
          nullable: true
        creation_time:
          type: integer
          format: int64
          description: Profile creation timestamp in Unix epoch milliseconds
          nullable: true
        modified_by:
          type: string
          description: Internal identifier of the last modifier
          nullable: true
        modified_by_pretty:
          type: string
          description: Display name of the last modifier
          nullable: true
        modification_time:
          type: integer
          format: int64
          description: Last modification timestamp in Unix epoch milliseconds
          nullable: true
        modules:
          type: object
          description: "JSON object containing the profile's security module configuration.\nThe schema varies by `type` and `platform`. Common top-level keys\nare module names (for example, `malware`, `exploit`, `agent_settings`), \neach containing mode and sub-option settings.\n"
          nullable: true
    GetProfilesRequestData:
      title: GetProfilesRequestData
      type: object
      description: Parameters for the `get_profiles` call
      required:
      - type
      properties:
        type:
          type: string
          enum:
          - prevention
          - extension
          description: |
            The category of profiles to retrieve.
            - `prevention` – standard endpoint prevention profiles managed by
              `ProfilesService` (malware, exploit, restrictions, agent-settings,
              exceptions, etc.)
            - `extension` – device-control and host-firewall profiles managed by
              `DeviceControlProfilesService`
        profile_ids:
          type: array
          description: |
            Optional list of profile IDs to filter by.
            When omitted or `null`, all profiles of the requested type are returned.
            When provided, only profiles whose `id` is in this list are returned.
            Must be a JSON array; passing a non-array value yields HTTP 400.
          items:
            type: integer
            format: int64
            nullable: true
```

## Get Legacy Exceptions Modules

> Get a list of supported legacy exception modules available in the tenant. Each module entry includes its `module_id`, supported `platforms`, and the `conditions_definition` schema that must be used when creating or editing a legacy exception rule for that module.\
> \
> **Note**: No request body required. Send an empty body.\
> 

```yaml
paths:
  "/public_api/v1/legacy_exceptions/get_modules":
    post:
      summary: Get Legacy Exceptions Modules
      operationId: get_legacy_exceptions_modules
      tags:
      - Endpoint Management
      description: |+
        Get a list of supported legacy exception modules available in the tenant. Each module entry includes its `module_id`, supported `platforms`, and the `conditions_definition` schema that must be used when creating or editing a legacy exception rule for that module.

        **Note**: No request body required. Send an empty body.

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
        description: No request body required. Send an empty body.
        required: false
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    items:
                      type: object
                      properties:
                        module_id:
                          type: integer
                          description: Unique numeric identifier for the module. Use as the `module` field in add/edit requests.
                        pretty_name:
                          type: string
                          description: Full display name including profile type category
                        title:
                          type: string
                          description: Short title of the module.
                        label:
                          type: string
                          description: Label describing what the exception allow-lists (for example, "Files / Folders in Allow List").
                        profile_type:
                          type: string
                          description: Category of the protection profile this module belongs to.
                        platforms:
                          type: array
                          description: List of platforms this module supports. Only use these platforms in add/edit requests for this module.
                          items:
                            type: string
                        conditions_definition:
                          type: object
                          description: Schema definition for the `conditions` object required when creating or editing a legacy exception rule for this module. Each key is a condition field name, and its value describes the expected schema and a human-readable description.
                          properties:
                            remoteIpsWhitelist:
                              type: object
                              properties:
                                schema:
                                  type: object
                                  properties:
                                    type:
                                      type: string
                                    items:
                                      type: object
                                      properties:
                                        type:
                                          type: string
                                    minItems:
                                      type: integer
                                description:
                                  type: string
                                  description: Human-readable description of the condition field.
        '400':
          description: Bad Request. Invalid Input.
        '401':
          description: Unauthorized access. User does not have the required license type to run this API.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
        '500':
          description: Internal Server Error.
...
```

