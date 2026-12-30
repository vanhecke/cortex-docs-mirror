# Models

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/models
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
API version: 1.0.0

## The PublicApiSuccessResponse object

```yaml
components:
  schemas:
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
```

## The PublicApiErrorResponse object

```yaml
components:
  schemas:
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
```

## The ResetInitialPasswordRequest object

```yaml
components:
  schemas:
    ResetInitialPasswordRequest:
      description: 'Body for `resetInitialPassword`. The `current_password` must match the factory default; the `new_password` is validated against Django''s password policy server-side.

        '
      type: object
      required:
      - current_password
      - new_password
      properties:
        current_password:
          type: string
          format: password
          minLength: 1
          description: The factory-default admin password.
        new_password:
          type: string
          format: password
          minLength: 1
          description: |
            New admin password. Structural minimum is one character;
            Django's `AUTH_PASSWORD_VALIDATORS` enforce real strength
            rules and surface their failures as `400`.
```

## The GenerateTokenRequest object

```yaml
components:
  schemas:
    GenerateTokenRequest:
      description: 'Body for `generateToken`. The `password` is the current admin password (post-reset).

        '
      type: object
      required:
      - password
      properties:
        password:
          type: string
          format: password
          minLength: 1
          description: Current admin password (set via [`resetInitialPassword`](#operation/resetInitialPassword)).
```

## The GenerateTokenReply object

```yaml
components:
  schemas:
    GenerateTokenReply:
      description: 'Payload of the `generateToken` success response. The `api_key` is returned exactly once.

        '
      type: object
      required:
      - api_key
      properties:
        api_key:
          type: string
          description: |
            Opaque short-lived (10-minute TTL) Bearer token. **Returned
            once** — store it immediately.
```

## The GenerateTokenSuccessResponse object

```yaml
components:
  schemas:
    GenerateTokenSuccessResponse:
      type: object
      description: Success envelope for [`generateToken`](#operation/generateToken).
      properties:
        reply:
          "$ref": "#/components/schemas/GenerateTokenReply"
    GenerateTokenReply:
      description: 'Payload of the `generateToken` success response. The `api_key` is returned exactly once.

        '
      type: object
      required:
      - api_key
      properties:
        api_key:
          type: string
          description: |
            Opaque short-lived (10-minute TTL) Bearer token. **Returned
            once** — store it immediately.
```

## The RegisterRequest object

```yaml
components:
  schemas:
    RegisterRequest:
      description: 'Body for `registerBroker`. The `token` is opaque to the broker — pass through verbatim from the tenant-side `generateRegistrationToken`.

        '
      type: object
      required:
      - token
      properties:
        token:
          type: string
          minLength: 1
          description: |
            Registration token previously issued by the tenant-side
            `POST /public_api/v1/brokers/registration_token/`.
        enforced:
          type: boolean
          default: false
          description: |
            Opt in to **enforced (tenant-takeover) mode**.

            When `false` (the default) the endpoint behaves exactly as it
            always has, including the already-registered idempotency
            short-circuit.

            When `true` **and** the broker is already registered, the broker
            is first unregistered, then its locally cached logs are
            **permanently discarded** (unless `keep_persistence` is `true`),
            then the normal registration flow runs.

            After a successful enforced registration the collector applets are
            left **stopped and deactivated**; the newly-assigned tenant
            re-pushes their configuration via cloud sync.

            **Irreversible, with no dry-run.** If `true` is used while the
            broker is registered to the **same** tenant, registration fails
            and the broker is left unregistered; unless `keep_persistence` is
            `true`, its cached logs are gone too. Use `true` only when
            deliberately re-homing a broker to a **different** tenant.

            When `true` and the broker is **not** currently registered, the
            flag has no effect — nothing is unregistered and no cache is
            cleared.
        keep_persistence:
          type: boolean
          default: false
          description: |
            Keep the broker's buffered logs during an enforced takeover. Only
            applies when `enforced` is `true` and the broker is already
            registered; otherwise silently ignored.

            When `true`, unregister still runs, but the message store and the
            dispatcher offline store are not cleared. Buffered logs are
            uploaded to the **new** tenant after registration.

            **Data ownership:** logs collected for the previous tenant are
            delivered to the new tenant.
```

## The RegisterReply object

```yaml
components:
  schemas:
    RegisterReply:
      description: 'Payload of the `registerBroker` success response. The `device_id` is the broker''s `PLATFORM_ID` used by the tenant inventory.

        '
      type: object
      required:
      - device_id
      properties:
        device_id:
          type: string
          description: |
            Broker's `PLATFORM_ID` — the identifier the broker is known
            by in the tenant inventory. Use this with the tenant-side
            API to manage the broker from the cloud.
```

## The RegisterSuccessResponse object

```yaml
components:
  schemas:
    RegisterSuccessResponse:
      type: object
      description: Success envelope for [`registerBroker`](#operation/registerBroker).
      properties:
        reply:
          "$ref": "#/components/schemas/RegisterReply"
    RegisterReply:
      description: 'Payload of the `registerBroker` success response. The `device_id` is the broker''s `PLATFORM_ID` used by the tenant inventory.

        '
      type: object
      required:
      - device_id
      properties:
        device_id:
          type: string
          description: |
            Broker's `PLATFORM_ID` — the identifier the broker is known
            by in the tenant inventory. Use this with the tenant-side
            API to manage the broker from the cloud.
```

## The SetNetworkInterfaceRequest object

```yaml
components:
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
```

## The SetInternalSubnetRequest object

```yaml
components:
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
```

## The SetProxyRequest object

```yaml
components:
  schemas:
    SetProxyRequest:
      type: object
      required:
      - proxy_type
      description: |
        `pwd` follows tristate semantics — omit (`null`) to preserve
        the stored password, set to `""` to clear it, set to a value
        to replace it. When `proxy_type` is non-empty, both `host` and
        `port` are required (cross-field rule, enforced server-side).
      properties:
        proxy_type:
          type: string
          enum:
          - ''
          - http
          - socks4
          - socks5
        host:
          type: string
          default: ''
        port:
          type: integer
          nullable: true
          minimum: 1
          maximum: 65535
        user:
          type: string
          default: ''
        pwd:
          type: string
          format: password
          nullable: true
          description: |
            Tristate: `null`/absent = keep existing, `""` = clear,
            `"value"` = set.
```

## The SetNtpRequest object

```yaml
components:
  schemas:
    SetNtpRequest:
      description: 'Body for `setNtp`. Replaces the broker''s NTP server list (between 1 and 10 entries).

        '
      type: object
      required:
      - ntp
      properties:
        ntp:
          type: array
          minItems: 1
          maxItems: 10
          items:
            type: string
            description: Hostname or IP of an NTP server.
```

## The SetSslCertificateRequest object

```yaml
components:
  schemas:
    SetSslCertificateRequest:
      description: 'Body for `setSslCertificate`. The `ssl_key` and `ssl_cert` are base64-encoded PEM payloads, each capped at ~1.4 MiB encoded.

        '
      type: object
      required:
      - ssl_key
      - ssl_cert
      properties:
        ssl_key:
          type: string
          format: password
          minLength: 1
          maxLength: 1500000
          description: Base64-encoded PEM private key (capped at ~1.4 MiB encoded).
        ssl_cert:
          type: string
          minLength: 1
          maxLength: 1500000
          description: Base64-encoded PEM certificate chain (capped at ~1.4 MiB encoded).
        ssl_key_name:
          type: string
          default: ''
          maxLength: 128
          description: Optional display name for the certificate (max 128 chars).
```

## The SetTrustedCaRequest object

```yaml
components:
  schemas:
    SetTrustedCaRequest:
      description: 'Body for `setTrustedCa`. The `file` is a base64-encoded PEM CA bundle, capped at ~1.4 MiB encoded.

        '
      type: object
      required:
      - file
      properties:
        file:
          type: string
          minLength: 1
          maxLength: 1500000
          description: Base64-encoded PEM CA bundle (capped at ~1.4 MiB encoded).
```
