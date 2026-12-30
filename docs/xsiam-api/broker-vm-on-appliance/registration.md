# Registration

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Registration
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/registration
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://{broker_host}
API version: 1.0.0

Register the broker against the Cortex tenant using a registration token previously issued via the tenant-side `POST /public_api/v1/brokers/registration_token/` endpoint (see `broker-papi.yaml`).

## Activate the broker against the Cortex tenant

> Activate this broker against the Cortex tenant by consuming a\
> registration token previously issued via the tenant-side\
> `POST /public_api/v1/brokers/registration_token/` endpoint\
> (see `broker-papi.yaml`).\
> \
> On success, the broker is registered and the response carries\
> the broker's `device_id` (the `PLATFORM_ID` that subsequently\
> identifies the broker in the tenant inventory).\
> \
> - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken).\
> - **Idempotency:** idempotent by default — calling again with the\
>   same (or any) valid token while already registered returns the\
>   existing `device_id`. Set `enforced` to `true` to bypass this\
>   short-circuit and re-home the broker to a different tenant.\
> - **Enforced mode:** `enforced: true` performs, in order,\
>   unregister → clear cached logs (skipped when `keep_persistence`\
>   is `true`) → registration. Cleared logs are permanently lost, the\
>   collector applets end stopped and deactivated, and the operation\
>   may run for several minutes. See the `enforced` field on\
>   `RegisterRequest`.\
> - **Keep persistence:** with `enforced: true`, setting\
>   `keep_persistence` to `true` retains buffered logs and uploads them\
>   to the **new** tenant. See the `keep_persistence` field on\
>   `RegisterRequest`.\
> - **Error opacity:** registration failures (proxy errors,\
>   connection failures, FQDN issues, invalid token shape) are\
>   collapsed into a single generic `500` response — internal\
>   detail is captured server-side per CWE-209 to avoid leaking\
>   configuration to unauthenticated-ish callers.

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
paths:
  "/public_api/v1/register":
    post:
      tags:
      - registration
      operationId: registerBroker
      summary: Activate the broker against the Cortex tenant
      description: |
        Activate this broker against the Cortex tenant by consuming a
        registration token previously issued via the tenant-side
        `POST /public_api/v1/brokers/registration_token/` endpoint
        (see `broker-papi.yaml`).

        On success, the broker is registered and the response carries
        the broker's `device_id` (the `PLATFORM_ID` that subsequently
        identifies the broker in the tenant inventory).

        - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken).
        - **Idempotency:** idempotent by default — calling again with the
          same (or any) valid token while already registered returns the
          existing `device_id`. Set `enforced` to `true` to bypass this
          short-circuit and re-home the broker to a different tenant.
        - **Enforced mode:** `enforced: true` performs, in order,
          unregister → clear cached logs (skipped when `keep_persistence`
          is `true`) → registration. Cleared logs are permanently lost, the
          collector applets end stopped and deactivated, and the operation
          may run for several minutes. See the `enforced` field on
          `RegisterRequest`.
        - **Keep persistence:** with `enforced: true`, setting
          `keep_persistence` to `true` retains buffered logs and uploads them
          to the **new** tenant. See the `keep_persistence` field on
          `RegisterRequest`.
        - **Error opacity:** registration failures (proxy errors,
          connection failures, FQDN issues, invalid token shape) are
          collapsed into a single generic `500` response — internal
          detail is captured server-side per CWE-209 to avoid leaking
          configuration to unauthenticated-ish callers.
      requestBody:
        required: true
        description: 'Carries the registration `token` issued by the tenant-side `generateRegistrationToken`, plus the optional `enforced` and `keep_persistence` flags.

          '
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/RegisterRequest"
      responses:
        '200':
          description: Broker registered (or already registered).
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/RegisterSuccessResponse"
        '400':
          description: |
            Pydantic validation failure (missing or empty `token`), or
            the token failed a structural validity check before the
            tenant call was made.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '500':
          description: Registration failed due to an internal error.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '503':
          description: |
            Enforced mode only. The takeover preamble did not complete, or
            another enforced registration is already running. Broker state
            depends on where the preamble stopped — check the registration
            state before retrying. Retryable.
          headers:
            Retry-After:
              description: Seconds to wait before retrying the request.
              schema:
                type: integer
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
```
