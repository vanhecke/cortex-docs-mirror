# Brokers

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Brokers
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/brokers
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/brokers
Applies to: Cortex XSIAM, Cortex XDR
Part: 4 of 5

## Generate a Broker VM registration token

> Issue a short-lived registration token to be used by a new Broker\
> VM during its first-time activation. The token is opaque to the\
> caller; pass it verbatim to the appliance's direct API\
> `/public_api/v1/register` endpoint (see\
> `broker-direct-papi.yaml`).\
> \
> **Not idempotent** — each call produces a new token.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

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
  schemas:
    GenerateTokenResponse:
      description: 'Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker''s direct API `/public_api/v1/register` endpoint.

        '
      type: object
      required:
      - token
      properties:
        token:
          type: string
          minLength: 1
          description: |
            Opaque registration token. Pass verbatim to the appliance's
            direct API `/public_api/v1/register` endpoint.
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
  responses:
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
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/registration_token/":
    post:
      tags:
      - brokers
      operationId: generateRegistrationToken
      summary: Generate a Broker VM registration token
      description: |
        Issue a short-lived registration token to be used by a new Broker
        VM during its first-time activation. The token is opaque to the
        caller; pass it verbatim to the appliance's direct API
        `/public_api/v1/register` endpoint (see
        `broker-direct-papi.yaml`).

        **Not idempotent** — each call produces a new token.

        **Required permission:** Data Broker > Broker Service > View/Edit.
      responses:
        '200':
          description: Token issued.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/GenerateTokenResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Reboot a Broker VM

> Request an asynchronous reboot of the broker's underlying operating\
> system. The endpoint returns immediately once the action is\
> enqueued; observe completion by inspecting the broker's status\
> through [`getBrokers`](#operation/getBrokers) — `status` will\
> cycle through reconnect states.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `404 Not Found` — `device_id` is unknown.\
> - `409 Conflict` — broker is disconnected and cannot receive the action.\
> \
> The returned `action_id` can also be polled via [`getActionStatus`](#operation/getActionStatus).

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
  schemas:
    LifecycleActionResponse:
      type: object
      description: Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
      required:
      - action_id
      properties:
        action_id:
          type: string
          description: |
            Opaque identifier of the asynchronous lifecycle action; poll
            [`getActionStatus`](#operation/getActionStatus).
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
  responses:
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
paths:
  "/public_api/v1/brokers/{device_id}/reboot/":
    post:
      tags:
      - brokers
      operationId: rebootBroker
      summary: Reboot a Broker VM
      description: |
        Request an asynchronous reboot of the broker's underlying operating
        system. The endpoint returns immediately once the action is
        enqueued; observe completion by inspecting the broker's status
        through [`getBrokers`](#operation/getBrokers) — `status` will
        cycle through reconnect states.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `404 Not Found` — `device_id` is unknown.
        - `409 Conflict` — broker is disconnected and cannot receive the action.

        The returned `action_id` can also be polled via [`getActionStatus`](#operation/getActionStatus).
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Reboot accepted; poll `action_id` for completion status.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/LifecycleActionResponse"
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

## Shut down a Broker VM

> Request an asynchronous shutdown of the broker. The broker becomes\
> `DISCONNECTED` once the OS powers down and will require manual\
> intervention (or hypervisor automation) to come back online.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `404 Not Found` — `device_id` is unknown.\
> - `409 Conflict` — broker is already disconnected.\
> \
> The returned `action_id` can also be polled via [`getActionStatus`](#operation/getActionStatus).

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
  schemas:
    LifecycleActionResponse:
      type: object
      description: Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
      required:
      - action_id
      properties:
        action_id:
          type: string
          description: |
            Opaque identifier of the asynchronous lifecycle action; poll
            [`getActionStatus`](#operation/getActionStatus).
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
  responses:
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
paths:
  "/public_api/v1/brokers/{device_id}/shutdown/":
    post:
      tags:
      - brokers
      operationId: shutdownBroker
      summary: Shut down a Broker VM
      description: |
        Request an asynchronous shutdown of the broker. The broker becomes
        `DISCONNECTED` once the OS powers down and will require manual
        intervention (or hypervisor automation) to come back online.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `404 Not Found` — `device_id` is unknown.
        - `409 Conflict` — broker is already disconnected.

        The returned `action_id` can also be polled via [`getActionStatus`](#operation/getActionStatus).
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Shutdown accepted; poll `action_id` for completion status.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/LifecycleActionResponse"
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

