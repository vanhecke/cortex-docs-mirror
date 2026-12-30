# Brokers

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Brokers
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/brokers
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/brokers
Applies to: Cortex XSIAM, Cortex XDR
Part: 3 of 5

## Edit a Broker VM

> Apply configuration changes to a single broker. Any field omitted\
> from the request body is left unchanged. The endpoint returns an\
> `action_id` for the asynchronous propagation of the change to the\
> broker; poll\
> [`getActionStatus`](#operation/getActionStatus) to observe completion.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> ### Mutually-exclusive concerns\
> \
> - `ssh_keys` entries must start with one of `ssh-rsa`,\
>   `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-` — otherwise `400`.\
> - `webui_port` must be an integer in `[1, 65535]`.\
> - `internal_network` must be a valid CIDR.\
> - When `auto_upgrade=true` and `upgrade_window` is provided with\
>   `start_time` and `end_time`, the window must be **at least\
>   4 hours long**.\
> \
> ### Notable error mappings\
> \
> - `404 Not Found` — `device_id` is unknown.\
> - `409 Conflict` — broker is currently disconnected.\
> - `403 Forbidden` — broker is a cluster member (edit the cluster\
>   configuration instead).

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
    EditBrokerRequestParams:
      type: object
      description: |
        Request body for [`editBroker`](#operation/editBroker). The patch
        fields are nested inside `request_data`.
      additionalProperties: false
      required:
      - request_data
      properties:
        request_data:
          "$ref": "#/components/schemas/EditBrokerFields"
    EditBrokerFields:
      type: object
      description: |
        Patch for a single broker. Any field omitted from the body is left
        unchanged. Server-side validation rules are described per-field
        below.
      additionalProperties: false
      properties:
        name:
          type: string
          description: New display name for the broker.
        fqdn:
          type: string
          description: New fully qualified domain name.
        proxy:
          "$ref": "#/components/schemas/ProxyConfig"
        webui_port:
          type: string
          description: |
            Port the broker's web UI listens on. Must parse as an integer
            in `[1, 65535]`.
        ntp:
          type: array
          description: List of NTP server hostnames or IPs.
          items:
            type: string
            minLength: 1
        internal_network:
          type: string
          description: 'Internal network CIDR. Must parse as an IPv4 network.

            '
        auto_upgrade:
          type: boolean
          description: |
            Master switch for auto-upgrade. When `true`, `upgrade_window`
            should also be provided.
        upgrade_window:
          "$ref": "#/components/schemas/UpgradeWindow"
        allow_monitoring:
          type: boolean
          description: Whether the broker reports monitoring metrics.
        ssh_enabled:
          type: boolean
          description: Whether SSH access to the broker is enabled.
        ssh_keys:
          type: array
          description: |
            Authorized SSH public keys. Each entry must start with one of
            `ssh-rsa`, `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-`.
          items:
            type: string
            minLength: 1
        welcome_message:
          type: string
          description: SSH login banner.
        ssl_crt:
          type: string
          description: PEM-encoded server certificate (paired with `ssl_key`).
        ssl_key:
          type: string
          description: PEM-encoded private key (paired with `ssl_crt`).
        ssl_crt_file_name:
          type: string
          description: Display name for the SSL certificate file.
        ssl_key_file_name:
          type: string
          description: Display name for the SSL key file.
        custom_ca:
          "$ref": "#/components/schemas/CustomCACertificate"
        broker_ui_password:
          type: string
          description: |
            New broker web-UI admin password (write-only; never returned
            by `getBrokers`).
          format: password
    ProxyConfig:
      type: object
      additionalProperties: false
      description: Broker outbound proxy configuration.
      properties:
        type:
          type: string
          enum:
          - none
          - http
          - socks4
          - socks5
          default: none
          description: Proxy protocol (lowercase).
        host:
          type: string
          description: Proxy host. Empty string disables.
        port:
          type: string
          description: Proxy port (string form, integer in `[1, 65535]`).
        user:
          type: string
          description: Proxy username.
        pass:
          type: string
          format: password
          description: Proxy password (write-only).
    UpgradeWindow:
      type: object
      additionalProperties: false
      description: |
        Recurring maintenance window for auto-upgrade. Must be at least
        4 hours long when both `start_time` and `end_time` are provided.
      properties:
        days:
          type: array
          description: |
            Days of the week the window applies. Accepts ISO weekday
            integers (1=Monday … 7=Sunday) or English day names
            ("Monday", "Tuesday", …).
          items:
            oneOf:
            - type: integer
              minimum: 1
              maximum: 7
            - type: string
              enum:
              - Monday
              - Tuesday
              - Wednesday
              - Thursday
              - Friday
              - Saturday
              - Sunday
        start_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        end_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        timezone:
          type: string
          description: IANA timezone identifier (e.g., `UTC`, `Europe/Berlin`).
        schedule:
          type: string
          enum:
          - any
          - specific
          description: |
            `any` = window applies any time of day on `days`; `specific`
            = window bounded by `start_time`/`end_time`.
    CustomCACertificate:
      type: object
      additionalProperties: false
      description: Custom trusted-CA certificate to install on the broker.
      properties:
        cert:
          type: string
          description: PEM-encoded CA certificate chain.
        name:
          type: string
          description: Display name for the certificate.
        details:
          type: string
          description: Free-form description.
    EditBrokerResponse:
      type: object
      description: Acknowledgement of an accepted edit.
      required:
      - action_id
      properties:
        action_id:
          type: string
          description: |
            Opaque identifier (UUID) of the asynchronous action; poll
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
    BadRequest:
      description: |
        Request validation failed. `errors` is present when the failure
        originates from Pydantic schema validation; otherwise only
        `description` is populated.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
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
  "/public_api/v1/brokers/{device_id}/":
    post:
      tags:
      - brokers
      operationId: editBroker
      summary: Edit a Broker VM
      description: |
        Apply configuration changes to a single broker. Any field omitted
        from the request body is left unchanged. The endpoint returns an
        `action_id` for the asynchronous propagation of the change to the
        broker; poll
        [`getActionStatus`](#operation/getActionStatus) to observe completion.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        ### Mutually-exclusive concerns

        - `ssh_keys` entries must start with one of `ssh-rsa`,
          `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-` — otherwise `400`.
        - `webui_port` must be an integer in `[1, 65535]`.
        - `internal_network` must be a valid CIDR.
        - When `auto_upgrade=true` and `upgrade_window` is provided with
          `start_time` and `end_time`, the window must be **at least
          4 hours long**.

        ### Notable error mappings

        - `404 Not Found` — `device_id` is unknown.
        - `409 Conflict` — broker is currently disconnected.
        - `403 Forbidden` — broker is a cluster member (edit the cluster
          configuration instead).
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      requestBody:
        required: true
        description: |
          Patch payload, nested inside `request_data` — every field is
          optional; omitted fields are left unchanged. See
          `EditBrokerFields` for the field set and per-field validation
          rules.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/EditBrokerRequestParams"
      responses:
        '201':
          description: |
            Edit accepted; poll `action_id` for propagation status. The
            action typically moves `SUBMITTED` → `IN_PROGRESS` →
            `COMPLETED` within seconds.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/EditBrokerResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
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

## Remove a Broker VM from the tenant

> Permanently de-register a broker. The broker is **not** uninstalled\
> from its host; it is simply removed from the tenant's inventory and\
> will be ignored by subsequent syncs.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `404 Not Found` — `device_id` is unknown.\
> - `403 Forbidden` — broker is a cluster member; remove it from the\
>   cluster first.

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
  "/public_api/v1/brokers/{device_id}/delete/":
    post:
      tags:
      - brokers
      operationId: removeBroker
      summary: Remove a Broker VM from the tenant
      description: |
        Permanently de-register a broker. The broker is **not** uninstalled
        from its host; it is simply removed from the tenant's inventory and
        will be ignored by subsequent syncs.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `404 Not Found` — `device_id` is unknown.
        - `403 Forbidden` — broker is a cluster member; remove it from the
          cluster first.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Broker removed.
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
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

