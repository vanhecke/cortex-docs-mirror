# Network configuration

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Network configuration
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/network-configuration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 4 of 4

## Install a custom trusted CA bundle

> Install a custom trusted-CA bundle on the broker so it trusts\
> certificates issued by an internal / private CA when reaching\
> out to upstream HTTPS services (proxies, SAML IdPs, syslog\
> secure_TCP targets, etc.).\
> \
> `file` is a **base64-encoded** PEM CA bundle, capped at\
> `MAX_BASE64_CA_BYTES` (\~1.4 MiB encoded).\
> \
> Returns `500` (not `200`) when `update-ca-certificates` fails on\
> the appliance.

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
  "/public_api/v1/network/trusted_ca":
    post:
      tags:
      - network
      operationId: setTrustedCa
      summary: Install a custom trusted CA bundle
      description: |
        Install a custom trusted-CA bundle on the broker so it trusts
        certificates issued by an internal / private CA when reaching
        out to upstream HTTPS services (proxies, SAML IdPs, syslog
        secure_TCP targets, etc.).

        `file` is a **base64-encoded** PEM CA bundle, capped at
        `MAX_BASE64_CA_BYTES` (~1.4 MiB encoded).

        Returns `500` (not `200`) when `update-ca-certificates` fails on
        the appliance.
      requestBody:
        required: true
        description: 'Carries a base64-encoded PEM CA bundle (`file`) to install as a custom trusted CA.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/SetTrustedCaRequest"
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
