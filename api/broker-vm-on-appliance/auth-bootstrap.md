# Auth (bootstrap)
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-on-appliance/auth-bootstrap, xdr-api/broker-vm-on-appliance/auth-bootstrap, cortex-cloud-api/broker-vm-on-appliance/auth-bootstrap

Two-step bootstrap on first connection — reset the factory password, then obtain a short-lived Bearer token used by every other endpoint in this spec. These two endpoints carry no Bearer themselves and are rate-limited at 5/min/IP.

**Note:**
The on-appliance Broker API is available on Broker VM version 32 and later. Ubuntu-based brokers do not support this API.

## Replace the factory-default admin password

> Replace the broker's factory-default admin password with one of\
> the operator's choosing. This is the \*\*first\*\* call that must\
> succeed against a freshly-provisioned broker — every other\
> endpoint (including \[\`generateToken\`]\(#operation/generateToken))\
> is blocked by \`InitialPasswordGateMiddleware\` until this returns\
> \`200\`.\
> \
> \- \*\*Authentication:\*\* the factory default password is the\
>   credential. No Bearer token is required.\
> \- \*\*Rate limit:\*\* 5 requests per minute per source IP.\
> \- \*\*Idempotency:\*\* \*\*not idempotent\*\* — the second call with the\
>   factory password returns \`403\`\
>   (\`PasswordAlreadyReset\`) because the password is no longer\
>   the factory default.\
> \- \*\*Password policy:\*\* structural minimum is one character;\
>   Django's \`AUTH\_PASSWORD\_VALIDATORS\` enforce strength rules\
>   and emit \`400\` with the full validator error chain.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Tag `auth`

**POST** `/public_api/v1/auth/reset-initial-password` (resetInitialPassword)
Replace the broker's factory-default admin password with one of the operator's choosing. This is the **first** call that must succeed against a freshly-provisioned broker — every other endpoint (including [`generateToken`](#operation/generateToken)) is blocked by `InitialPasswordGateMiddleware` until this returns `200`. - **Authentication:** the factory default password is the credential. No Bearer token is required. - **Rate limit:** 5 requests per minute per source IP. - **Idempotency:** **not idempotent** — the second call with the factory password returns `403` (`PasswordAlreadyReset`) because the password is no longer the factory default. - **Password policy:** structural minimum is one character; Django's `AUTH_PASSWORD_VALIDATORS` enforce strength rules and emit `400` with the full validator error chain.
Request body (application/json, required): Carries the factory `current_password` and the new admin `new_password`.:
- `ResetInitialPasswordRequest`
Responses:
- 200: Password successfully replaced. Proceed to [`generateToken`](#operation/generateToken).
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or the proposed new password failed Django's password validators.
  - `PublicApiErrorResponse`
- 401: `current_password` does not match the stored factory password.
  - `PublicApiErrorResponse`
- 403: Initial password has already been reset on this broker.
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`

Schemas:
- `ResetInitialPasswordRequest` (object): Body for `resetInitialPassword`. The `current_password` must match the factory default; the `new_password` is validated against Django's password policy server-side.
  - Body for `resetInitialPassword`. The `current_password` must match the factory default; the `new_password` is validated against Django's password policy server-side.
  - `current_password` (string password, required, minLength 1): The factory-default admin password.
  - `new_password` (string password, required, minLength 1): New admin password. Structural minimum is one character; Django's `AUTH_PASSWORD_VALIDATORS` enforce real strength rules and surface their failures as `400`.
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Obtain a 10-minute Bearer token

> Authenticate with the admin password and receive a short-lived\
> opaque API token (TTL \*\*10 minutes\*\*) used to call every other\
> endpoint in this spec. The token is returned \*\*once\*\* — store it\
> immediately.\
> \
> \- \*\*Authentication:\*\* the password in the body is the credential;\
>   no Bearer required.\
> \- \*\*Rate limit:\*\* 5 requests per minute per source IP.\
> \- \*\*Gating:\*\* requires \[\`resetInitialPassword\`]\(#operation/resetInitialPassword)\
>   to have already succeeded (otherwise \`403\`).\
> \- \*\*Token lifetime:\*\* 10 minutes from issuance, not from last\
>   use. To renew, call this endpoint again.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Tag `auth`

**POST** `/public_api/v1/auth/token` (generateToken)
Authenticate with the admin password and receive a short-lived opaque API token (TTL **10 minutes**) used to call every other endpoint in this spec. The token is returned **once** — store it immediately. - **Authentication:** the password in the body is the credential; no Bearer required. - **Rate limit:** 5 requests per minute per source IP. - **Gating:** requires [`resetInitialPassword`](#operation/resetInitialPassword) to have already succeeded (otherwise `403`). - **Token lifetime:** 10 minutes from issuance, not from last use. To renew, call this endpoint again.
Request body (application/json, required): Carries the admin `password` (set via `resetInitialPassword`) used to mint a 10-minute Bearer token.:
- `GenerateTokenRequest`
Responses:
- 200: Token issued.
  - `GenerateTokenSuccessResponse`
- 400: Pydantic validation failure (missing or empty `password`).
  - `PublicApiErrorResponse`
- 401: Authentication failed.
  - `PublicApiErrorResponse`
- 403: Either the initial password has not been reset (call [`resetInitialPassword`](#operation/resetInitialPassword) first), or the supplied password is still the factory default.
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`

Schemas:
- `GenerateTokenRequest` (object): Body for `generateToken`. The `password` is the current admin password (post-reset).
  - Body for `generateToken`. The `password` is the current admin password (post-reset).
  - `password` (string password, required, minLength 1): Current admin password (set via [`resetInitialPassword`](#operation/resetInitialPassword)).
- `GenerateTokenSuccessResponse` (object): Success envelope for [`generateToken`](#operation/generateToken).
  - Success envelope for [`generateToken`](#operation/generateToken).
  - `reply` (`GenerateTokenReply`)
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.
- `GenerateTokenReply` (object): Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - `api_key` (string, required): Opaque short-lived (10-minute TTL) Bearer token. **Returned once** — store it immediately.
