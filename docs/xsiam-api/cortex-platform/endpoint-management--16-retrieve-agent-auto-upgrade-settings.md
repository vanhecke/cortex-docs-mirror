# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 16 of 19
## Retrieve agent auto-upgrade settings

> Returns the current agent auto upgrade configuration for the tenant, including the number of parallel upgrades allowed. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/auto_upgrade":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve agent auto-upgrade settings
      description: |-
        Returns the current agent auto upgrade configuration for the tenant, including the number of parallel upgrades allowed. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getAgentAutoUpgrade
      responses:
        '200':
          description: Successful response containing the current auto-upgrade configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AgentAutoUpgradeResponse"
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
    AgentAutoUpgradeResponse:
      type: object
      description: Current agent auto-upgrade configuration.
      properties:
        reply:
          type: object
          properties:
            amount_of_parallel_upgrades:
              type: integer
              description: The current maximum number of agents that can be upgraded simultaneously.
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

## Update agent auto-upgrade settings

> Updates the agent auto upgrade configuration for the tenant. Changes to parallel upgrade limits take effect immediately. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/auto_upgrade/set":
    post:
      tags:
      - Endpoint Management
      summary: Update agent auto-upgrade settings
      description: |-
        Updates the agent auto upgrade configuration for the tenant. Changes to parallel upgrade limits take effect immediately. During the first week of a new agent release rollout, only a single batch of agents is upgraded. After that, auto-upgrades continue to be deployed across your network with the number of parallel upgrades as configured.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setAgentAutoUpgrade
      requestBody:
        required: true
        description: Agent auto upgrade configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetAgentAutoUpgradeRequest"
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
    SetAgentAutoUpgradeRequest:
      type: object
      description: Request payload for updating agent auto-upgrade configuration.
      properties:
        request_data:
          type: object
          required:
          - amount_of_parallel_upgrades
          properties:
            amount_of_parallel_upgrades:
              type: integer
              minimum: 1
              maximum: 2000
              description: Specify the desired maximum number of agents to upgrade simultaneously.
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

## Retrieve WildFire analysis settings

> Returns the current WildFire analysis configuration for the tenant, including whether analysis scoring is enabled for files that received a Benign verdict.\
> \
> The WildFire analysis score for Benign-verdict files indicates WildFire's confidence level in that verdict. For example, files signed by a trusted signer receive a high-confidence Benign score, while files that showed no suspicious behavior at test time receive a lower-confidence score. When this setting is enabled, Cortex applies additional verification to Benign Low Confidence files using the active Malware Security profile settings.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/wildfire_analysis":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve WildFire analysis settings
      description: |-
        Returns the current WildFire analysis configuration for the tenant, including whether analysis scoring is enabled for files that received a Benign verdict.

        The WildFire analysis score for Benign-verdict files indicates WildFire's confidence level in that verdict. For example, files signed by a trusted signer receive a high-confidence Benign score, while files that showed no suspicious behavior at test time receive a lower-confidence score. When this setting is enabled, Cortex applies additional verification to Benign Low Confidence files using the active Malware Security profile settings.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getWildfireAnalysis
      responses:
        '200':
          description: Successful response containing the current WildFire analysis configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/WildfireAnalysisResponse"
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
    WildfireAnalysisResponse:
      type: object
      description: Current WildFire analysis configuration.
      properties:
        reply:
          type: object
          properties:
            enable_wildfire_analysis_scoring_for_benign_verdicts:
              type: boolean
              description: Indicates whether WildFire analysis scoring is currently applied to files that received a benign verdict.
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

## Update WildFire analysis settings

> Updates the WildFire analysis configuration for the tenant. When enabled, Cortex applies additional verification to files that received a Benign Low Confidence verdict from WildFire, enforcing the active Malware Security profile settings (local analysis, Allow, or Block).\
> \
> **Note:** Disabling this setting takes immediate effect on new file hashes, fresh agent installations, and existing security policies. However, it may take up to one week to take effect on existing agents due to agent-side caching.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/wildfire_analysis/set":
    post:
      tags:
      - Endpoint Management
      summary: Update WildFire analysis settings
      description: |-
        Updates the WildFire analysis configuration for the tenant. When enabled, Cortex applies additional verification to files that received a Benign Low Confidence verdict from WildFire, enforcing the active Malware Security profile settings (local analysis, Allow, or Block).

        **Note:** Disabling this setting takes immediate effect on new file hashes, fresh agent installations, and existing security policies. However, it may take up to one week to take effect on existing agents due to agent-side caching.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setWildfireAnalysis
      requestBody:
        required: true
        description: WildFire analysis configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetWildfireAnalysisRequest"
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
    SetWildfireAnalysisRequest:
      type: object
      description: Request payload for updating WildFire analysis configuration.
      properties:
        request_data:
          type: object
          required:
          - enable_wildfire_analysis_scoring_for_benign_verdicts
          properties:
            enable_wildfire_analysis_scoring_for_benign_verdicts:
              type: boolean
              description: Set to `true` to enable WildFire analysis scoring for files that received a benign verdict.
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

