# Brokers

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Brokers
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/brokers
Part: 5 of 5
## Upgrade a Broker VM to the latest available version

> Trigger an asynchronous upgrade of the broker to the most recent\
> version available for its OS family. The broker will reboot one or\
> more times during the upgrade; observe progress via\
> [`getBrokers`](#operation/getBrokers).\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `404 Not Found` — `device_id` is unknown.\
> - `409 Conflict` — broker is disconnected.\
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
      description: Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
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
  "/public_api/v1/brokers/{device_id}/upgrade/":
    post:
      tags:
      - brokers
      operationId: upgradeBroker
      summary: Upgrade a Broker VM to the latest available version
      description: |
        Trigger an asynchronous upgrade of the broker to the most recent
        version available for its OS family. The broker will reboot one or
        more times during the upgrade; observe progress via
        [`getBrokers`](#operation/getBrokers).

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `404 Not Found` — `device_id` is unknown.
        - `409 Conflict` — broker is disconnected.

        The returned `action_id` can also be polled via [`getActionStatus`](#operation/getActionStatus).
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Upgrade accepted; poll `action_id` for completion status.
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

## Trigger an on-demand OS update on a Broker VM

> **Disabled by default.** This endpoint is gated behind the tenant\
> feature flag `broker_enable_os_updates_on_demand`, which is off by\
> default. When the flag is disabled the request is rejected with\
> `400 Bad Request` before any action is enqueued.\
> \
> Enqueue an on-demand operating-system update on the broker. The\
> endpoint returns immediately once the action is dispatched to the\
> broker; the actual OS update runs out-of-band afterwards. The\
> returned `action_id` tracks dispatch of the action, not the\
> OS-update outcome — poll it via\
> [`getActionStatus`](#operation/getActionStatus) to observe dispatch\
> state. Use the `os_updates_status`, `os_updates_version` and\
> `latest_os_updates_version` fields returned by\
> [`getBrokers`](#operation/getBrokers) to see whether an update is\
> available and whether it has been applied.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — on-demand OS update is disabled for this tenant.\
> - `404 Not Found` — `device_id` is unknown.\
> - `409 Conflict` — broker is disconnected and cannot receive the action.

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
      description: Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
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
  "/public_api/v1/brokers/{device_id}/os_update/":
    post:
      tags:
      - brokers
      operationId: osUpdateBroker
      summary: Trigger an on-demand OS update on a Broker VM
      description: |
        **Disabled by default.** This endpoint is gated behind the tenant
        feature flag `broker_enable_os_updates_on_demand`, which is off by
        default. When the flag is disabled the request is rejected with
        `400 Bad Request` before any action is enqueued.

        Enqueue an on-demand operating-system update on the broker. The
        endpoint returns immediately once the action is dispatched to the
        broker; the actual OS update runs out-of-band afterwards. The
        returned `action_id` tracks dispatch of the action, not the
        OS-update outcome — poll it via
        [`getActionStatus`](#operation/getActionStatus) to observe dispatch
        state. Use the `os_updates_status`, `os_updates_version` and
        `latest_os_updates_version` fields returned by
        [`getBrokers`](#operation/getBrokers) to see whether an update is
        available and whether it has been applied.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `400 Bad Request` — on-demand OS update is disabled for this tenant.
        - `404 Not Found` — `device_id` is unknown.
        - `409 Conflict` — broker is disconnected and cannot receive the action.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: |
            OS update accepted for dispatch. Poll `action_id` via
            `getActionStatus` to track dispatch — not the OS-update outcome
            itself.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/LifecycleActionResponse"
        '400':
          description: |
            On-demand OS update is disabled for this tenant (feature flag
            `broker_enable_os_updates_on_demand` is off, the default).
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PapiErrorEnvelope"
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
