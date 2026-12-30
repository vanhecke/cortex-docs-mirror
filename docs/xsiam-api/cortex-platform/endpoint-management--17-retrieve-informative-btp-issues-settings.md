# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 17 of 19
## Retrieve informative BTP issues settings

> Returns the current configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions.\
> \
> When enabled, BTP alerts are shown with unique, descriptive names and descriptions that provide immediate clarity into the detected behavior without requiring drill-down into each alert. This setting only affects new alerts, existing alerts are not retroactively updated.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/informative_btp_issues":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve informative BTP issues settings
      description: |-
        Returns the current configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions.

        When enabled, BTP alerts are shown with unique, descriptive names and descriptions that provide immediate clarity into the detected behavior without requiring drill-down into each alert. This setting only affects new alerts, existing alerts are not retroactively updated.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getInformativeBTPIssues
      responses:
        '200':
          description: Successful response containing the current BTP issues configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/InformativeBTPIssuesResponse"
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
    InformativeBTPIssuesResponse:
      type: object
      description: Current informative BTP issues display configuration.
      properties:
        reply:
          type: object
          properties:
            display_unique_and_informative_btp_rules:
              type: boolean
              description: Indicates whether unique and informative Behavioral Threat Protection (BTP) rules are currently displayed in the console.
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

## Update informative BTP issues settings

> Updates the configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions. When enabled, new BTP alerts include unique, descriptive names and descriptions for immediate clarity. Existing alerts are not retroactively updated.\
> \
> **Important:** Update any existing filters, starring policies, exclusion policies, scoring rules, log forwarding queries, or XSOAR/third-party SIEM automation rules to support the changes before enabling this setting.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/informative_btp_issues/set":
    post:
      tags:
      - Endpoint Management
      summary: Update informative BTP issues settings
      description: |-
        Updates the configuration for displaying informative Behavioral Threat Protection (BTP) alert names and descriptions. When enabled, new BTP alerts include unique, descriptive names and descriptions for immediate clarity. Existing alerts are not retroactively updated.

        **Important:** Update any existing filters, starring policies, exclusion policies, scoring rules, log forwarding queries, or XSOAR/third-party SIEM automation rules to support the changes before enabling this setting.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setInformativeBTPIssues
      requestBody:
        required: true
        description: Informative BTP issues display configuration to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetInformativeBTPIssuesRequest"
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
    SetInformativeBTPIssuesRequest:
      type: object
      description: Request payload for updating informative BTP issues display configuration.
      properties:
        request_data:
          type: object
          required:
          - display_unique_and_informative_btp_rules
          properties:
            display_unique_and_informative_btp_rules:
              type: boolean
              description: Set to `true` to display unique and informative Behavioral Threat Protection (BTP) rules in the console.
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

## Retrieve log collection settings

> Returns the current Cortex XDR log collection configuration for the tenant.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/cortex_xdr_log_collection":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve log collection settings
      description: |-
        Returns the current Cortex XDR log collection configuration for the tenant.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getCortexXDRLogCollection
      responses:
        '200':
          description: Successful response containing the current log collection configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/LogCollectionResponse"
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
    LogCollectionResponse:
      type: object
      description: Current Cortex XDR log collection configuration.
      properties:
        reply:
          type: object
          properties:
            allow_logs_collection:
              type: boolean
              description: Indicates whether agents are currently allowed to collect and send diagnostic logs.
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

## Update log collection settings

> Updates the Cortex XDR log collection configuration for the tenant.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/cortex_xdr_log_collection/set":
    post:
      tags:
      - Endpoint Management
      summary: Update log collection settings
      description: |-
        Updates the Cortex XDR log collection configuration for the tenant.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setCortexXDRLogCollection
      requestBody:
        required: true
        description: Cortex XDR log collection configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetLogCollectionRequest"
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
    SetLogCollectionRequest:
      type: object
      description: Request payload for updating Cortex XDR log collection configuration.
      properties:
        request_data:
          type: object
          required:
          - allow_logs_collection
          properties:
            allow_logs_collection:
              type: boolean
              description: Set to `true` to allow agents to collect and send diagnostic logs.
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

## Retrieve action center expiration settings

> Returns the current action center expiration settings, in days, for each action type. Only action types available under the tenant's licenses and enabled features are returned.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/action_center_expiration":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve action center expiration settings
      description: |-
        Returns the current action center expiration settings, in days, for each action type. Only action types available under the tenant's licenses and enabled features are returned.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getActionCenterExpiration
      responses:
        '200':
          description: Successful response containing the current action center expiration settings.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ActionCenterExpirationResponse"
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
    ActionCenterExpirationResponse:
      type: object
      description: Current action center expiration settings. Keys represent action types and values represent the current expiration in days.
      properties:
        reply:
          type: object
          additionalProperties:
            type: integer
            description: The current expiration in days for the action type.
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

