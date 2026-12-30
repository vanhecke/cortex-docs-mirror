# Network configuration

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Network configuration
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/network-configuration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 2 of 4

## Configure (or disable) a physical network interface

> Configure a physical NIC on the broker:\
> - `interface_type=''` — disable the interface.\
> - `interface_type='dhcp'` — enable DHCP.\
> - `interface_type='static'` — enable static configuration\
>   (additionally requires `address` and `netmask`; `gateway`\
>   optional).\
> \
> ⚠️ Operationally Dangerous. A bad configuration can render the\
> VM unreachable. Console-recovery is required to undo a\
> misconfiguration.

```yaml
security:
- PublicApiToken: []
components:
  securitySchemes:
    PublicApiToken:
      type: http
      scheme: bearer
      bearerFormat: opaque
      description: |
        Short-lived (10-minute TTL) opaque API token issued by
        [`generateToken`](#operation/generateToken). Sent as
        `Authorization: Bearer <token>`. A token that expires mid-request
        does NOT abort the response (DRF authenticates once at request
        start).
  schemas:
    SetNetworkInterfaceRequest:
      type: object
      required:
      - interface_type
      - name
      description: |
        When `interface_type='static'`, both `address` and `netmask`
        must additionally be non-empty (enforced by Pydantic's
        `_static_requires_address` model validator).
      properties:
        interface_type:
          type: string
          enum:
          - ''
          - dhcp
          - static
          description: |
            `''` disables the interface. `'dhcp'` enables DHCP. `'static'`
            requires `address` and `netmask`.
        name:
          type: string
          minLength: 1
          maxLength: 64
          description: Interface name (e.g., `eth0`, `eth1`).
        address:
          type: string
          default: ''
          description: IPv4 address. Required when `interface_type='static'`.
        netmask:
          type: string
          default: ''
          description: IPv4 netmask. Required when `interface_type='static'`.
        gateway:
          type: string
          default: ''
          description: Default gateway. Optional; at most one gateway is allowed across all interfaces.
        dns:
          type: array
          maxItems: 8
          default: []
          items:
            type: string
          description: DNS servers (up to 8 entries).
        is_admin:
          type: boolean
          default: false
          description: Whether this interface serves the broker's admin UI.
    PublicApiSuccessResponse:
      type: object
      description: |
        Canonical envelope for every successful (`2xx`) JSON response.
        Wraps the per-endpoint payload (or `null` when the operation
        carries no body content).
      properties:
        reply:
          nullable: true
          description: |
            Endpoint-specific payload. Schema varies; see each
            operation's `200.content.schema`.
    PublicApiErrorResponse:
      type: object
      description: 'Canonical envelope for every error (`4xx`/`5xx`) JSON response.

        '
      required:
      - error
      properties:
        error:
          type: string
          description: |
            Human-readable error message. Pydantic validation failures
            are rendered as `"<field>: <message>; <field>: <message>; ..."`
            (semicolon-separated) by `format_pydantic_errors`.
        reply:
          nullable: true
          description: |
            Always `null` on error responses. Present in the envelope to
            keep the JSON shape consistent with success responses.
  responses:
    EmptyOk:
      description: Operation succeeded; response carries the empty envelope.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiSuccessResponse"
    BadRequest:
      description: |
        Request body failed Pydantic validation, or a semantic
        validation check (CIDR shape, PEM well-formedness, ...) failed
        in the handler.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    Unauthorized:
      description: Missing, malformed, or expired Bearer token.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    InitialPasswordRequired:
      description: |
        `InitialPasswordGateMiddleware` blocked the request because the
        factory-default admin password has not yet been replaced via
        [`resetInitialPassword`](#operation/resetInitialPassword).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    NetworkConflict:
      description: |
        Operation conflicts with the appliance's current state: subnet
        overlap with an existing physical interface, interface already
        configured the requested way, gateway already set on another
        interface, etc.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    RateLimited:
      description: |
        Caller exceeded the per-IP rate limit on this endpoint (5/min
        on the two bootstrap endpoints, 1/sec on the six network
        endpoints).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    InternalServerError:
      description: Unexpected server-side failure; details captured in broker logs.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
paths:
  "/public_api/v1/network/interface":
    post:
      tags:
      - network
      operationId: setNetworkInterface
      summary: Configure (or disable) a physical network interface
      description: |
        Configure a physical NIC on the broker:
        - `interface_type=''` — disable the interface.
        - `interface_type='dhcp'` — enable DHCP.
        - `interface_type='static'` — enable static configuration
          (additionally requires `address` and `netmask`; `gateway`
          optional).

        ⚠️ Operationally Dangerous. A bad configuration can render the
        VM unreachable. Console-recovery is required to undo a
        misconfiguration.
      requestBody:
        required: true
        description: 'Carries the network-interface configuration (`interface_type`, `name`, `address`, `netmask`, `gateway`, `dns`, `is_admin`).

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetNetworkInterfaceRequest"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '409':
          "$ref": "#/components/responses/NetworkConflict"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Set the Docker internal subnet

> Replace the **parent address pool** used by Docker's per-network\
> allocator on the broker. Docker's allocator carves slices of\
> width `parent_prefix + DOCKER_SUBNET_ADDITIONAL_BITS` (currently\
> +2) from this pool — a `/18` parent therefore yields `/20`\
> per-network bridges. To leave room for more than one per-network\
> bridge, supply a parent prefix of `/22` or wider.\
> \
> ⚠️ Operationally Dangerous. The Docker daemon is restarted,\
> which restarts every container on the bridge network. Expect\
> **30-60 seconds of broker-wide unavailability** — including\
> this PAPI itself, which will return 502/connection-refused\
> during the window. Treat as fire-and-poll.\
> \
> A subnet that overlaps an existing physical interface is\
> rejected with `409`.

```yaml
security:
- PublicApiToken: []
components:
  securitySchemes:
    PublicApiToken:
      type: http
      scheme: bearer
      bearerFormat: opaque
      description: |
        Short-lived (10-minute TTL) opaque API token issued by
        [`generateToken`](#operation/generateToken). Sent as
        `Authorization: Bearer <token>`. A token that expires mid-request
        does NOT abort the response (DRF authenticates once at request
        start).
  schemas:
    SetInternalSubnetRequest:
      description: 'Body for `setInternalSubnet`. The `docker_subnet` is the parent address pool, not a single bridge subnet — see the endpoint description for pool semantics.

        '
      type: object
      required:
      - docker_subnet
      properties:
        docker_subnet:
          type: string
          minLength: 1
          maxLength: 64
          description: |
            Parent address pool CIDR. Per-network bridges are carved
            from this pool at `parent_prefix + 2` width (e.g., a `/18`
            yields `/20` bridges).
    PublicApiSuccessResponse:
      type: object
      description: |
        Canonical envelope for every successful (`2xx`) JSON response.
        Wraps the per-endpoint payload (or `null` when the operation
        carries no body content).
      properties:
        reply:
          nullable: true
          description: |
            Endpoint-specific payload. Schema varies; see each
            operation's `200.content.schema`.
    PublicApiErrorResponse:
      type: object
      description: 'Canonical envelope for every error (`4xx`/`5xx`) JSON response.

        '
      required:
      - error
      properties:
        error:
          type: string
          description: |
            Human-readable error message. Pydantic validation failures
            are rendered as `"<field>: <message>; <field>: <message>; ..."`
            (semicolon-separated) by `format_pydantic_errors`.
        reply:
          nullable: true
          description: |
            Always `null` on error responses. Present in the envelope to
            keep the JSON shape consistent with success responses.
  responses:
    EmptyOk:
      description: Operation succeeded; response carries the empty envelope.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiSuccessResponse"
    BadRequest:
      description: |
        Request body failed Pydantic validation, or a semantic
        validation check (CIDR shape, PEM well-formedness, ...) failed
        in the handler.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    Unauthorized:
      description: Missing, malformed, or expired Bearer token.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    InitialPasswordRequired:
      description: |
        `InitialPasswordGateMiddleware` blocked the request because the
        factory-default admin password has not yet been replaced via
        [`resetInitialPassword`](#operation/resetInitialPassword).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    NetworkConflict:
      description: |
        Operation conflicts with the appliance's current state: subnet
        overlap with an existing physical interface, interface already
        configured the requested way, gateway already set on another
        interface, etc.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    RateLimited:
      description: |
        Caller exceeded the per-IP rate limit on this endpoint (5/min
        on the two bootstrap endpoints, 1/sec on the six network
        endpoints).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    InternalServerError:
      description: Unexpected server-side failure; details captured in broker logs.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
paths:
  "/public_api/v1/network/internal_subnet":
    post:
      tags:
      - network
      operationId: setInternalSubnet
      summary: Set the Docker internal subnet
      description: |
        Replace the **parent address pool** used by Docker's per-network
        allocator on the broker. Docker's allocator carves slices of
        width `parent_prefix + DOCKER_SUBNET_ADDITIONAL_BITS` (currently
        +2) from this pool — a `/18` parent therefore yields `/20`
        per-network bridges. To leave room for more than one per-network
        bridge, supply a parent prefix of `/22` or wider.

        ⚠️ Operationally Dangerous. The Docker daemon is restarted,
        which restarts every container on the bridge network. Expect
        **30-60 seconds of broker-wide unavailability** — including
        this PAPI itself, which will return 502/connection-refused
        during the window. Treat as fire-and-poll.

        A subnet that overlaps an existing physical interface is
        rejected with `409`.
      requestBody:
        required: true
        description: 'Carries the parent CIDR (`docker_subnet`) used as Docker''s per-network address pool.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetInternalSubnetRequest"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '409':
          "$ref": "#/components/responses/NetworkConflict"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

