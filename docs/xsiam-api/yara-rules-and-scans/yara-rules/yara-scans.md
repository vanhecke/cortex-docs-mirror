# YARA Scans

Path: Cortex XSIAM APIs > YARA Rules and Scans > YARA Rules > YARA Scans
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/yara-rules-and-scans/yara-rules/yara-scans
Summary: Start and abort on-demand YARA scans on your endpoints.
Server: https://api-yourfqdn
API version: 1.0.0
Start and abort on-demand YARA scans that run your rules against selected endpoints.

## Start a YARA scan

> Starts an on-demand YARA scan that runs the selected rules against the selected endpoints.\
> \
> The response returns an `action_id`. Use this ID to track the scan in the Cortex XSIAM console\
> and to abort the scan with the Abort a YARA scan endpoint.\
> \
> By default, the scan covers the full file system of each endpoint. To narrow the scan, set\
> `scope_type` to `include` or `exclude` and list the paths in `scope_content`. The two fields are\
> interdependent: if you provide one, you must provide the other.\
> \
> Paths in `scope_content` must use Windows format with backslashes, and can be a drive path\
> (`C:\Windows\System32`), an environment variable (`%WINDIR%\System32`), a UNC path\
> (`\\server\share`), or a wildcard pattern (`*.exe`).\
> \
> **Note:** > A single scan accepts up to 500 rules, up to 2000 endpoints, and up to 50 scope paths. YARA\
> > scans run on Windows endpoints with agent version 9.4.0 or later.\

> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> **Required permission:** Response > Action Center > View/Edit

```yaml
security:
- api-key-header-x-xdr-auth-id: []
  api-key-header-authorization: []
components:
  securitySchemes:
    api-key-header-x-xdr-auth-id:
      type: apiKey
      name: x-xdr-auth-id
      in: header
      description: The API key ID.
    api-key-header-authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key.
  schemas:
    YaraStartScanRequest:
      type: object
      description: Request to start an on-demand YARA scan.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The scan definition.
          required:
          - scan_name
          - rule_ids
          - endpoint_ids
          properties:
            scan_name:
              type: string
              minLength: 1
              maxLength: 100
              description: A name for the scan, used to identify it in the Cortex XSIAM console.
            rule_ids:
              type: array
              description: |
                The IDs of the YARA rules to scan with. Provide at least 1 ID and no more than 500 IDs.
                Duplicate values are rejected.
              minItems: 1
              maxItems: 500
              uniqueItems: true
              items:
                type: string
            endpoint_ids:
              type: array
              description: 'The IDs of the endpoints to scan. Provide at least 1 ID and no more than 2000 IDs.

                '
              minItems: 1
              maxItems: 2000
              items:
                type: string
            scope_type:
              type: string
              nullable: true
              description: |
                Whether `scope_content` lists paths to scan or paths to skip. Required when
                `scope_content` is provided. When omitted, the scan covers the full file system.
              enum:
              - include
              - exclude
            scope_content:
              type: array
              description: |
                The file or folder paths to include in or exclude from the scan, up to 50 paths.
                Required when `scope_type` is provided. Paths must use Windows format with backslashes.
              maxItems: 50
              items:
                type: string
    YaraStartScanResponse:
      type: object
      description: The identifier of the scan that was created.
      properties:
        reply:
          type: object
          properties:
            action_id:
              type: integer
              description: The ID of the scan action. Use this value to track or abort the scan.
    ErrorResponse:
      type: object
      description: Standard error response returned when a request fails.
      properties:
        reply:
          type: object
          description: Error details container.
          properties:
            err_code:
              type: integer
              description: Numeric error code identifying the type of error.
            err_msg:
              type: string
              description: Human-readable error message describing what went wrong.
            err_extra:
              type: string
              description: Additional context about the error, if available.
  responses:
    BadRequest:
      description: Bad request. The request was malformed or contained invalid parameters.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Unauthorized:
      description: Unauthorized. Authentication credentials are missing or invalid.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    PaymentRequired:
      description: |
        Payment required. Your tenant does not have the required license, or the YARA rules and scans
        feature is not enabled.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Forbidden. The API key does not have the required permissions.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/endpoints/start_yara_scan/":
    post:
      tags:
      - YARA Scans
      summary: Start a YARA scan
      operationId: startYaraScan
      description: |
        Starts an on-demand YARA scan that runs the selected rules against the selected endpoints.

        The response returns an `action_id`. Use this ID to track the scan in the Cortex XSIAM console
        and to abort the scan with the Abort a YARA scan endpoint.

        By default, the scan covers the full file system of each endpoint. To narrow the scan, set
        `scope_type` to `include` or `exclude` and list the paths in `scope_content`. The two fields are
        interdependent: if you provide one, you must provide the other.

        Paths in `scope_content` must use Windows format with backslashes, and can be a drive path
        (`C:\Windows\System32`), an environment variable (`%WINDIR%\System32`), a UNC path
        (`\\server\share`), or a wildcard pattern (`*.exe`).

        {% hint style="info" %}
        A single scan accepts up to 500 rules, up to 2000 endpoints, and up to 50 scope paths. YARA
        scans run on Windows endpoints with agent version 9.4.0 or later.
        {% endhint %}

        Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.

        **Required permission:** Response > Action Center > View/Edit
      requestBody:
        required: true
        description: The scan definition.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/YaraStartScanRequest"
      responses:
        '200':
          description: The scan was created successfully.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/YaraStartScanResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '402':
          "$ref": "#/components/responses/PaymentRequired"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Abort a YARA scan

> Aborts a running YARA scan.\
> \
> Pass the `action_id` returned by the Start a YARA scan endpoint. Cortex creates a separate abort\
> action and returns its ID in the response, so the `action_id` in the response differs from the\
> one you sent.\
> \
> Aborting stops the scan on endpoints that have not finished. Results already reported by\
> endpoints that completed the scan are retained.\
> \
> Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.\
> \
> **Required permission:** Response > Action Center > View/Edit

```yaml
security:
- api-key-header-x-xdr-auth-id: []
  api-key-header-authorization: []
components:
  securitySchemes:
    api-key-header-x-xdr-auth-id:
      type: apiKey
      name: x-xdr-auth-id
      in: header
      description: The API key ID.
    api-key-header-authorization:
      type: apiKey
      name: Authorization
      in: header
      description: The API key.
  schemas:
    YaraAbortScanRequest:
      type: object
      description: Request to abort a running YARA scan.
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The request payload envelope.
          required:
          - action_id
          properties:
            action_id:
              type: integer
              minimum: 1
              description: The ID of the scan action to abort, as returned by the Start a YARA scan endpoint.
    YaraAbortScanResponse:
      type: object
      description: The identifier of the abort action that was created.
      properties:
        reply:
          type: object
          properties:
            action_id:
              type: integer
              description: The ID of the abort action. This differs from the ID of the scan being aborted.
    ErrorResponse:
      type: object
      description: Standard error response returned when a request fails.
      properties:
        reply:
          type: object
          description: Error details container.
          properties:
            err_code:
              type: integer
              description: Numeric error code identifying the type of error.
            err_msg:
              type: string
              description: Human-readable error message describing what went wrong.
            err_extra:
              type: string
              description: Additional context about the error, if available.
  responses:
    BadRequest:
      description: Bad request. The request was malformed or contained invalid parameters.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Unauthorized:
      description: Unauthorized. Authentication credentials are missing or invalid.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    PaymentRequired:
      description: |
        Payment required. Your tenant does not have the required license, or the YARA rules and scans
        feature is not enabled.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    Forbidden:
      description: Forbidden. The API key does not have the required permissions.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
    InternalServerError:
      description: Internal server error.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/ErrorResponse"
paths:
  "/public_api/v1/endpoints/abort_yara_scan/":
    post:
      tags:
      - YARA Scans
      summary: Abort a YARA scan
      operationId: abortYaraScan
      description: |
        Aborts a running YARA scan.

        Pass the `action_id` returned by the Start a YARA scan endpoint. Cortex creates a separate abort
        action and returns its ID in the response, so the `action_id` in the response differs from the
        one you sent.

        Aborting stops the scan on endpoints that have not finished. Results already reported by
        endpoints that completed the scan are retained.

        Required licenses: Requires Cortex XSIAM Enterprise, Premium, or any other Cortex XSIAM license that includes endpoints.

        **Required permission:** Response > Action Center > View/Edit
      requestBody:
        required: true
        description: The scan to abort.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/YaraAbortScanRequest"
      responses:
        '200':
          description: The abort action was created successfully.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/YaraAbortScanResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '402':
          "$ref": "#/components/responses/PaymentRequired"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          description: Not found. No scan matches the specified `action_id`.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
