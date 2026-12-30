# Network configuration

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Network configuration
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/network-configuration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 3 of 4

## Configure the outbound HTTP/SOCKS proxy

> Configure the outbound proxy used by all broker services for\
> upstream connectivity.\
> \
> - `proxy_type=''` disables the proxy.\
> - When `proxy_type` is set, `host` and `port` are required.\
> - `pwd` follows tristate semantics:\
>   - **omitted / `null`** — keep the existing stored password.\
>   - **`""`** — clear the password.\
>   - **`"value"`** — set the password to `value`.\
> \
> Side effect: triggers `restart_services_and_applets()` — services\
> handling the in-flight API request are deliberately excluded so\
> the response can return cleanly.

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
  "/public_api/v1/network/proxy":
    post:
      tags:
      - network
      operationId: setProxy
      summary: Configure the outbound HTTP/SOCKS proxy
      description: |
        Configure the outbound proxy used by all broker services for
        upstream connectivity.

        - `proxy_type=''` disables the proxy.
        - When `proxy_type` is set, `host` and `port` are required.
        - `pwd` follows tristate semantics:
          - **omitted / `null`** — keep the existing stored password.
          - **`""`** — clear the password.
          - **`"value"`** — set the password to `value`.

        Side effect: triggers `restart_services_and_applets()` — services
        handling the in-flight API request are deliberately excluded so
        the response can return cleanly.
      requestBody:
        required: true
        description: 'Carries the outbound proxy configuration (`proxy_type`, `host`, `port`, `user`, `pwd`). See `pwd` tristate semantics in the operation description.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetProxyRequest"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Replace the configured NTP servers

> Replace the broker's NTP server list. At least one entry is\
> required, at most `MAX_NTP_SERVERS` (10).\
> \
> **Reachability is NOT pre-validated.** Servers that are\
> unreachable from the broker are silently accepted (parity with\
> the WebUI). The broker reports NTP-sync failures through normal\
> monitoring channels.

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
  "/public_api/v1/network/ntp":
    post:
      tags:
      - network
      operationId: setNtp
      summary: Replace the configured NTP servers
      description: |
        Replace the broker's NTP server list. At least one entry is
        required, at most `MAX_NTP_SERVERS` (10).

        **Reachability is NOT pre-validated.** Servers that are
        unreachable from the broker are silently accepted (parity with
        the WebUI). The broker reports NTP-sync failures through normal
        monitoring channels.
      requestBody:
        required: true
        description: 'Carries the replacement list of `ntp` servers (1..10 entries).

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetNtpRequest"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Install a custom SSL serving certificate

> Install a custom private key + certificate-chain pair as the\
> broker's HTTPS serving identity (replacing the self-signed\
> default that ships with a fresh broker).\
> \
> Both `ssl_key` and `ssl_cert` are **base64-encoded** PEM\
> payloads. Each is capped at `MAX_BASE64_CERT_BYTES` (\~1.4 MiB\
> encoded) to bound the body size.\
> \
> ⚠️ Operationally Dangerous. The nginx serving cert is\
> replaced; a malformed PEM may break HTTPS access (in-flight\
> sessions remain valid; the next handshake uses the new cert).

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
  "/public_api/v1/network/ssl_certificate":
    post:
      tags:
      - network
      operationId: setSslCertificate
      summary: Install a custom SSL serving certificate
      description: |
        Install a custom private key + certificate-chain pair as the
        broker's HTTPS serving identity (replacing the self-signed
        default that ships with a fresh broker).

        Both `ssl_key` and `ssl_cert` are **base64-encoded** PEM
        payloads. Each is capped at `MAX_BASE64_CERT_BYTES` (~1.4 MiB
        encoded) to bound the body size.

        ⚠️ Operationally Dangerous. The nginx serving cert is
        replaced; a malformed PEM may break HTTPS access (in-flight
        sessions remain valid; the next handshake uses the new cert).
      requestBody:
        required: true
        description: 'Carries base64-encoded PEM `ssl_key` + `ssl_cert` to install as the broker''s HTTPS serving identity.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetSslCertificateRequest"
      responses:
        '200':
          "$ref": "#/components/responses/EmptyOk"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '429':
          "$ref": "#/components/responses/RateLimited"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

