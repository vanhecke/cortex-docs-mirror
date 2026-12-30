# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 18 of 19
## Update action center expiration settings

> Updates the action center expiration settings for one or more action types. Specify each action type as a key and its expiration in days as the value. Values must be between 1 and 30. You must specify at least one action type, and only action types that support configurable expiration are accepted.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/action_center_expiration/set":
    post:
      tags:
      - Endpoint Management
      summary: Update action center expiration settings
      description: |-
        Updates the action center expiration settings for one or more action types. Specify each action type as a key and its expiration in days as the value. Values must be between 1 and 30. You must specify at least one action type, and only action types that support configurable expiration are accepted.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setActionCenterExpiration
      requestBody:
        required: true
        description: Action center expiration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetActionCenterExpirationRequest"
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
    SetActionCenterExpirationRequest:
      type: object
      description: Request payload for updating action center expiration settings. Specify action types as keys and the expiration in days as values.
      properties:
        request_data:
          type: object
          additionalProperties:
            type: integer
            minimum: 1
            maximum: 30
            description: The expiration in days for the action type. Must be between 1 and 30.
          minProperties: 1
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

## Retrieve critical environment versions settings

> Returns the current configuration for critical environment version monitoring.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/critical_environment_versions":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve critical environment versions settings
      description: |-
        Returns the current configuration for critical environment version monitoring.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getCriticalEnvironmentVersions
      responses:
        '200':
          description: Successful response containing the current critical environment versions configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CriticalEnvironmentVersionsResponse"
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
    CriticalEnvironmentVersionsResponse:
      type: object
      description: Current critical environment versions configuration.
      properties:
        reply:
          type: object
          properties:
            enabled_critical_environment_versions:
              type: boolean
              description: Indicates whether version enforcement is currently enabled for agents in critical environments.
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

## Update critical environment versions settings

> Updates the configuration for critical environment version monitoring.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/critical_environment_versions/set":
    post:
      tags:
      - Endpoint Management
      summary: Update critical environment versions settings
      description: |-
        Updates the configuration for critical environment version monitoring.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setCriticalEnvironmentVersions
      requestBody:
        required: true
        description: Critical environment versions configuration to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetCriticalEnvironmentVersionsRequest"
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
    SetCriticalEnvironmentVersionsRequest:
      type: object
      description: Request payload for updating critical environment versions configuration.
      properties:
        request_data:
          type: object
          required:
          - enabled_critical_environment_versions
          properties:
            enabled_critical_environment_versions:
              type: boolean
              description: Set to `true` to enable version enforcement for agents in critical environments.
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

## Retrieve advanced analysis settings

> Returns the current advanced analysis configuration for the tenant, including automatic file upload and exception application settings.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/advanced_analysis":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve advanced analysis settings
      description: |-
        Returns the current advanced analysis configuration for the tenant, including automatic file upload and exception application settings.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getAdvancedAnalysis
      responses:
        '200':
          description: Successful response containing the current advanced analysis configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/AdvancedAnalysisResponse"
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
    AdvancedAnalysisResponse:
      type: object
      description: Current advanced analysis configuration.
      properties:
        reply:
          type: object
          properties:
            automatically_upload_defined_issue_data_files:
              type: boolean
              description: Indicates whether defined issue data files are currently uploaded automatically for analysis.
            automatically_apply_advanced_analysis_exceptions:
              type: boolean
              description: Indicates whether advanced analysis exceptions are currently applied automatically.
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

## Update advanced analysis settings

> Updates the advanced analysis configuration for the tenant. Changes to file upload and exception settings take effect immediately.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/advanced_analysis/set":
    post:
      tags:
      - Endpoint Management
      summary: Update advanced analysis settings
      description: |-
        Updates the advanced analysis configuration for the tenant. Changes to file upload and exception settings take effect immediately.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setAdvancedAnalysis
      requestBody:
        required: true
        description: Advanced analysis configuration settings to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetAdvancedAnalysisRequest"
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
    SetAdvancedAnalysisRequest:
      type: object
      description: Request payload for updating advanced analysis configuration.
      properties:
        request_data:
          type: object
          required:
          - automatically_upload_defined_issue_data_files
          - automatically_apply_advanced_analysis_exceptions
          properties:
            automatically_upload_defined_issue_data_files:
              type: boolean
              description: Set to `true` to automatically upload defined issue data files for analysis.
            automatically_apply_advanced_analysis_exceptions:
              type: boolean
              description: Set to `true` to automatically apply advanced analysis exceptions.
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

