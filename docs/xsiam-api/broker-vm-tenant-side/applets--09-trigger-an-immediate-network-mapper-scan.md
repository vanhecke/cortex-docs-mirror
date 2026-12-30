# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 9 of 9

## Trigger an immediate Network Mapper scan

> Bypass the configured scanning schedule and trigger an immediate\
> scan from the broker's Network Mapper applet. The request has no\
> body; the action is enqueued and acknowledged synchronously.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — broker is disconnected, or the\
>   `network_mapper` applet is not currently active.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  parameters:
    DeviceIdPath:
      name: device_id
      in: path
      required: true
      description: The broker device identifier as returned by `getBrokers`.
      schema:
        type: string
        minLength: 1
  responses:
    EmptyOk:
      description: Action accepted; no response body content.
      content:
        application/json:
          schema:
            type: object
            required:
            - reply
            properties:
              reply:
                type: object
                additionalProperties: false
                description: Empty object on success.
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    NotFound:
      description: The targeted resource does not exist.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Conflict:
      description: |
        The action cannot proceed in the current state — most commonly,
        the broker is disconnected, or an applet is not in the required
        active/inactive state.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
  schemas:
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
paths:
  "/public_api/v1/brokers/{device_id}/applets/network_mapper/scan_now/":
    post:
      tags:
      - applets
      operationId: networkMapperScanNow
      summary: Trigger an immediate Network Mapper scan
      description: |
        Bypass the configured scanning schedule and trigger an immediate
        scan from the broker's Network Mapper applet. The request has no
        body; the action is enqueued and acknowledged synchronously.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `404 Not Found` — broker is unknown.
        - `409 Conflict` — broker is disconnected, or the
          `network_mapper` applet is not currently active.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
