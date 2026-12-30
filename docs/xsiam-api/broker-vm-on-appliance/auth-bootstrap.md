# Auth (bootstrap)

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Auth (bootstrap)
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/auth-bootstrap
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/auth-bootstrap
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/auth-bootstrap
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://{broker_host}
API version: 1.0.0

Two-step bootstrap on first connection — reset the factory password, then obtain a short-lived Bearer token used by every other endpoint in this spec. These two endpoints carry no Bearer themselves and are rate-limited at 5/min/IP.

> **Note:** The on-appliance Broker API is available on Broker VM version 32 and later. Ubuntu-based brokers do not support this API.

## Replace the factory-default admin password

> Replace the broker's factory-default admin password with one of\
> the operator's choosing. This is the **first** call that must\
> succeed against a freshly-provisioned broker — every other\
> endpoint (including [`generateToken`](#operation/generateToken))\
> is blocked by `InitialPasswordGateMiddleware` until this returns\
> `200`.\
> \
> - **Authentication:** the factory default password is the\
>   credential. No Bearer token is required.\
> - **Rate limit:** 5 requests per minute per source IP.\
> - **Idempotency:** **not idempotent** — the second call with the\
>   factory password returns `403`\
>   (`PasswordAlreadyReset`) because the password is no longer\
>   the factory default.\
> - **Password policy:** structural minimum is one character;\
>   Django's `AUTH_PASSWORD_VALIDATORS` enforce strength rules\
>   and emit `400` with the full validator error chain.

```yaml
security: []
paths:
  "/public_api/v1/auth/reset-initial-password":
    post:
      tags:
      - auth
      operationId: resetInitialPassword
      summary: Replace the factory-default admin password
      description: |
        Replace the broker's factory-default admin password with one of
        the operator's choosing. This is the **first** call that must
        succeed against a freshly-provisioned broker — every other
        endpoint (including [`generateToken`](#operation/generateToken))
        is blocked by `InitialPasswordGateMiddleware` until this returns
        `200`.

        - **Authentication:** the factory default password is the
          credential. No Bearer token is required.
        - **Rate limit:** 5 requests per minute per source IP.
        - **Idempotency:** **not idempotent** — the second call with the
          factory password returns `403`
          (`PasswordAlreadyReset`) because the password is no longer
          the factory default.
        - **Password policy:** structural minimum is one character;
          Django's `AUTH_PASSWORD_VALIDATORS` enforce strength rules
          and emit `400` with the full validator error chain.
      requestBody:
        required: true
        description: 'Carries the factory `current_password` and the new admin `new_password`.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/ResetInitialPasswordRequest"
      responses:
        '200':
          description: Password successfully replaced. Proceed to [`generateToken`](#operation/generateToken).
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiSuccessResponse"
        '400':
          description: |
            Request body failed Pydantic validation, or the proposed new
            password failed Django's password validators.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '401':
          description: "`current_password` does not match the stored factory password.\n"
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '403':
          description: Initial password has already been reset on this broker.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '429':
          "$ref": "#/components/responses/RateLimited"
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
    RateLimited:
      description: |
        Caller exceeded the per-IP rate limit on this endpoint (5/min
        on the two bootstrap endpoints, 1/sec on the six network
        endpoints).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
```

## Obtain a 10-minute Bearer token

> Authenticate with the admin password and receive a short-lived\
> opaque API token (TTL **10 minutes**) used to call every other\
> endpoint in this spec. The token is returned **once** — store it\
> immediately.\
> \
> - **Authentication:** the password in the body is the credential;\
>   no Bearer required.\
> - **Rate limit:** 5 requests per minute per source IP.\
> - **Gating:** requires [`resetInitialPassword`](#operation/resetInitialPassword)\
>   to have already succeeded (otherwise `403`).\
> - **Token lifetime:** 10 minutes from issuance, not from last\
>   use. To renew, call this endpoint again.

```yaml
security: []
paths:
  "/public_api/v1/auth/token":
    post:
      tags:
      - auth
      operationId: generateToken
      summary: Obtain a 10-minute Bearer token
      description: |
        Authenticate with the admin password and receive a short-lived
        opaque API token (TTL **10 minutes**) used to call every other
        endpoint in this spec. The token is returned **once** — store it
        immediately.

        - **Authentication:** the password in the body is the credential;
          no Bearer required.
        - **Rate limit:** 5 requests per minute per source IP.
        - **Gating:** requires [`resetInitialPassword`](#operation/resetInitialPassword)
          to have already succeeded (otherwise `403`).
        - **Token lifetime:** 10 minutes from issuance, not from last
          use. To renew, call this endpoint again.
      requestBody:
        required: true
        description: 'Carries the admin `password` (set via `resetInitialPassword`) used to mint a 10-minute Bearer token.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GenerateTokenRequest"
      responses:
        '200':
          description: Token issued.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GenerateTokenSuccessResponse"
        '400':
          description: Pydantic validation failure (missing or empty `password`).
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '401':
          description: Authentication failed.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '403':
          description: |
            Either the initial password has not been reset (call
            [`resetInitialPassword`](#operation/resetInitialPassword) first),
            or the supplied password is still the factory default.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '429':
          "$ref": "#/components/responses/RateLimited"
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
    RateLimited:
      description: |
        Caller exceeded the per-IP rate limit on this endpoint (5/min
        on the two bootstrap endpoints, 1/sec on the six network
        endpoints).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
```
