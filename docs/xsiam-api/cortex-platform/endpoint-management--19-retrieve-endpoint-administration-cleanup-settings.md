# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 19 of 19
## Retrieve endpoint administration cleanup settings

> Returns the current endpoint administration cleanup configuration, including whether periodic duplicate cleanup is enabled, the matching criteria used to identify duplicates (hostname, IP address, MAC address), and the cleanup frequency. Periodic duplicate cleanup removes redundant endpoint entries from the endpoint administration table, retaining only the most recent record for each endpoint. This is useful when endpoints re-register after hardware changes, preventing stale or conflicting records in the management console.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/endpoint_administration_cleanup":
    post:
      tags:
      - Endpoint Management
      summary: Retrieve endpoint administration cleanup settings
      description: |-
        Returns the current endpoint administration cleanup configuration, including whether periodic duplicate cleanup is enabled, the matching criteria used to identify duplicates (hostname, IP address, MAC address), and the cleanup frequency. Periodic duplicate cleanup removes redundant endpoint entries from the endpoint administration table, retaining only the most recent record for each endpoint. This is useful when endpoints re-register after hardware changes, preventing stale or conflicting records in the management console.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: getEndpointAdministrationCleanup
      responses:
        '200':
          description: Successful response containing the current cleanup configuration.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/EndpointAdministrationCleanupResponse"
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
    EndpointAdministrationCleanupResponse:
      type: object
      description: Current endpoint administration cleanup configuration.
      properties:
        reply:
          type: object
          properties:
            periodic_duplicate_cleanup:
              type: boolean
              description: Indicates whether periodic cleanup of duplicate endpoints is currently enabled.
            host_name:
              type: boolean
              nullable: true
              description: Indicates whether hostname is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            ip:
              type: boolean
              nullable: true
              description: Indicates whether IP address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            mac:
              type: boolean
              nullable: true
              description: Indicates whether MAC address is currently used as a criterion for identifying duplicate endpoints. Null if cleanup has never been configured.
            time_interval_hours:
              type: integer
              enum:
              - 6
              - 12
              - 24
              - 168
              nullable: true
              description: |
                The current time interval in hours between cleanup runs. Null if cleanup has never been configured.
                Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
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

## Update endpoint administration cleanup settings

> Updates the endpoint administration cleanup configuration for the tenant. When periodic duplicate cleanup is enabled, the system will remove duplicate endpoint entries from the administration table at the configured frequency, retaining only the most recent record.\
> \
> When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.\
> \
> **Note:** Data for a deleted endpoint is retained for 90 days from its last connection. If a deleted endpoint reconnects, its existing data is recovered.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.

```yaml
paths:
  "/public_api/v1/configurations/agent/endpoint_administration_cleanup/set":
    post:
      tags:
      - Endpoint Management
      summary: Update endpoint administration cleanup settings
      description: |-
        Updates the endpoint administration cleanup configuration for the tenant. When periodic duplicate cleanup is enabled, the system will remove duplicate endpoint entries from the administration table at the configured frequency, retaining only the most recent record.

        When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.

        **Note:** Data for a deleted endpoint is retained for 90 days from its last connection. If a deleted endpoint reconnects, its existing data is recovered.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM.
      operationId: setEndpointAdministrationCleanup
      requestBody:
        required: true
        description: Endpoint administration cleanup configuration to update.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetEndpointAdministrationCleanupRequest"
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
    SetEndpointAdministrationCleanupRequest:
      type: object
      description: Request payload for updating endpoint administration cleanup configuration. When `periodic_duplicate_cleanup` is `true`, at least one of `host_name`, `ip`, or `mac` must be `true`, and `time_interval_hours` is required.
      properties:
        request_data:
          type: object
          required:
          - periodic_duplicate_cleanup
          properties:
            periodic_duplicate_cleanup:
              type: boolean
              description: Set to `true` to enable periodic cleanup of duplicate endpoints.
            host_name:
              type: boolean
              nullable: true
              description: Set to `true` to use hostname as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            ip:
              type: boolean
              nullable: true
              description: Set to `true` to use IP address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            mac:
              type: boolean
              nullable: true
              description: Set to `true` to use MAC address as a criterion for identifying duplicate endpoints. Set to null to ignore this criterion.
            time_interval_hours:
              type: integer
              enum:
              - 6
              - 12
              - 24
              - 168
              nullable: true
              description: |
                Specify the time interval in hours between cleanup runs. Required when `periodic_duplicate_cleanup` is `true`.
                Valid values: `6` (every 6 hours), `12` (every 12 hours), `24` (daily), `168` (weekly).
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
