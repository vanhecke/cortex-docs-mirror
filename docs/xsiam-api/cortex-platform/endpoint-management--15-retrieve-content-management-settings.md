# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 15 of 19
## Retrieve content management settings

> Returns the current content management settings configured for agents in your organization, including bandwidth control allocation and minor content version update settings. Use this endpoint to view the bandwidth limits configured for content distribution and determine whether minor content updates are enabled for enhanced threat protection.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/content_management":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve content management settings
      description: |-
        Returns the current content management settings configured for agents in your organization, including bandwidth control allocation and minor content version update settings. Use this endpoint to view the bandwidth limits configured for content distribution and determine whether minor content updates are enabled for enhanced threat protection.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getContentManagement
      responses:
        '200':
          description: Successful response containing the current content management configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ContentManagementResponse"
        '400':
          description: Bad request. The request was malformed or contained invalid parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized. Authentication credentials are missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden. The API key does not have the required permissions.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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
components:
  schemas:
    ContentManagementResponse:
      type: object
      description: Current content management configuration settings.
      properties:
        reply:
          type: object
          properties:
            enable_bandwidth_control:
              type: boolean
              description: Indicates whether bandwidth control is currently enabled for agent network consumption during content updates and package downloads.
            bandwidth_in_mbps:
              type: integer
              description: The current maximum bandwidth in Mbps allocated for content downloads.
            enable_minor_content_version_updates:
              type: boolean
              description: Indicates whether automatic minor content updates between major content releases are enabled.
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP-aligned error code.
            err_msg:
              type: string
              description: Human-readable error message.
            err_extra:
              description: 'Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.

                '
              oneOf:
              - type: string
              - type: object
                additionalProperties: true
```

## Update content management settings

> Updates the content management settings for agents in your organization, including bandwidth control allocation and minor content version update settings. Configure the maximum bandwidth allocated for content distribution between 20 and 10000 Mbps to control agent network consumption. You can also enable or disable minor content version updates to control how frequently agents receive incremental threat protection updates between major content releases.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/content_management/set":
    post:
      tags:
      - Endpoint Management
      summary: Update content management settings
      description: |-
        Updates the content management settings for agents in your organization, including bandwidth control allocation and minor content version update settings. Configure the maximum bandwidth allocated for content distribution between 20 and 10000 Mbps to control agent network consumption. You can also enable or disable minor content version updates to control how frequently agents receive incremental threat protection updates between major content releases.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setContentManagement
      requestBody:
        required: true
        description: Content management configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetContentManagementRequest"
      responses:
        '200':
          description: Successful response indicating the configuration was updated.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BaseResponse"
        '400':
          description: Bad request. The request was malformed or contained invalid parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden. The API key does not have the required permissions.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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
components:
  schemas:
    SetContentManagementRequest:
      type: object
      description: Request payload for updating agent content management settings.
      properties:
        request_data:
          type: object
          required:
          - enable_bandwidth_control
          - bandwidth_in_mbps
          - enable_minor_content_version_updates
          properties:
            enable_bandwidth_control:
              type: boolean
              description: Enables bandwidth control for the agent network consumption during content updates and package downloads.
            bandwidth_in_mbps:
              type: integer
              minimum: 20
              maximum: 10000
              description: Defines the maximum bandwidth allocated for agent content downloads in megabits per second (Mbps). Must be between 20 and 10000 Mbps.
            enable_minor_content_version_updates:
              type: boolean
              description: Enables delivery of minor content updates between major content releases. When `true`, the agents receive more frequent content updates to improve their ability to protect against emerging threats. When `false`, agents receive updates only during major content releases.
          additionalProperties: false
    BaseResponse:
      type: object
      description: Response returned when a configuration update succeeds. A `200` status indicates success.
      properties:
        reply:
          type: object
          nullable: true
          description: Always `null` for configuration update operations.
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP-aligned error code.
            err_msg:
              type: string
              description: Human-readable error message.
            err_extra:
              description: 'Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.

                '
              oneOf:
              - type: string
              - type: object
                additionalProperties: true
```

## Retrieve agent status configurations

> Returns the current agent status configurations for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not impact the VDI or Temporary Session agents.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/agent_status":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve agent status configurations
      description: |-
        Returns the current agent status configurations for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not impact the VDI or Temporary Session agents.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getAgentStatus
      responses:
        '200':
          description: Successful response containing the current agent status configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AgentStatusResponse"
        '400':
          description: Bad request. The request was malformed or contained invalid parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized. Authentication credentials are missing or invalid.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden. The API key does not have the required permissions.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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
components:
  schemas:
    AgentStatusResponse:
      type: object
      description: Current agent status timeout configuration.
      properties:
        reply:
          type: object
          properties:
            license_revocation_after_lost_connection:
              type: integer
              description: Indicates the current number of days after which the license is revoked when an agent loses connection to Cortex.
            agent_deletion_retention:
              type: integer
              description: Indicates the number of days to retain agent data before deletion from the Cortex database after loss of connection.
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP-aligned error code.
            err_msg:
              type: string
              description: Human-readable error message.
            err_extra:
              description: 'Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.

                '
              oneOf:
              - type: string
              - type: object
                additionalProperties: true
```

## Update the Agent license revocation and deletion period.

> Updates the agent status configuration for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not affect the VDI or Temporary Session agents.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/agent_status/set":
    post:
      tags:
      - Endpoint Management
      summary: Update the Agent license revocation and deletion period.
      description: |-
        Updates the agent status configuration for the tenant such as license revocation and deletion settings. This configuration applies to standard endpoints only and does not affect the VDI or Temporary Session agents.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setAgentStatus
      requestBody:
        required: true
        description: Agent status timeout configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetAgentStatusRequest"
      responses:
        '200':
          description: Successful response indicating the configuration was updated.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BaseResponse"
        '400':
          description: Bad request. The request was malformed or contained invalid parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized. Authentication credentials are missing or invalid, or the API key has a restricted scope. This operation requires access to all endpoints.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden. The API key does not have the required permissions.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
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
components:
  schemas:
    SetAgentStatusRequest:
      type: object
      description: Request payload for updating agent status timeout configuration.
      properties:
        request_data:
          type: object
          required:
          - license_revocation_after_lost_connection
          - agent_deletion_retention
          properties:
            license_revocation_after_lost_connection:
              type: integer
              minimum: 2
              maximum: 60
              description: Number of days after which the license is revoked when an agent loses connection to Cortex. Day one is counted as the first 24 hours with no connection.
              default: 30
            agent_deletion_retention:
              type: integer
              minimum: 3
              maximum: 360
              description: Number of days to retain agent data before deletion from the Cortex database after loss of connection. Ensure that this value is greater than the `license_revocation_after_lost_connection` period. Day one is counted as the first 24 hours with no connection.
              default: 180
    BaseResponse:
      type: object
      description: Response returned when a configuration update succeeds. A `200` status indicates success.
      properties:
        reply:
          type: object
          nullable: true
          description: Always `null` for configuration update operations.
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: HTTP-aligned error code.
            err_msg:
              type: string
              description: Human-readable error message.
            err_extra:
              description: 'Additional context about the error (field names, IDs, invalid values, etc.). Shape varies by error type. Depending on the endpoint, this is a string or an object.

                '
              oneOf:
              - type: string
              - type: object
                additionalProperties: true
```

