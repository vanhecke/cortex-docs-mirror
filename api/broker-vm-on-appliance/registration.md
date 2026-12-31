# Registration
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-on-appliance/registration, xdr-api/broker-vm-on-appliance/registration, cortex-cloud-api/broker-vm-on-appliance/registration

Register the broker against the Cortex tenant using a registration token previously issued via the tenant-side `POST /public_api/v1/brokers/registration_token/` endpoint (see `broker-papi.yaml`).

## Activate the broker against the Cortex tenant

> Activate this broker against the Cortex tenant by consuming a\
> registration token previously issued via the tenant-side\
> \`POST /public\_api/v1/brokers/registration\_token/\` endpoint\
> (see \`broker-papi.yaml\`).\
> \
> On success, the broker is registered and the response carries\
> the broker's \`device\_id\` (the \`PLATFORM\_ID\` that subsequently\
> identifies the broker in the tenant inventory).\
> \
> \- \*\*Authentication:\*\* Bearer token from \[\`generateToken\`]\(#operation/generateToken).\
> \- \*\*Idempotency:\*\* idempotent by default — calling again with the\
>   same (or any) valid token while already registered returns the\
>   existing \`device\_id\`. Set \`enforced\` to \`true\` to bypass this\
>   short-circuit and re-home the broker to a different tenant.\
> \- \*\*Enforced mode:\*\* \`enforced: true\` performs, in order,\
>   unregister → clear cached logs (skipped when \`keep\_persistence\`\
>   is \`true\`) → registration. Cleared logs are permanently lost, the\
>   collector applets end stopped and deactivated, and the operation\
>   may run for several minutes. See the \`enforced\` field on\
>   \`RegisterRequest\`.\
> \- \*\*Keep persistence:\*\* with \`enforced: true\`, setting\
>   \`keep\_persistence\` to \`true\` retains buffered logs and uploads them\
>   to the \*\*new\*\* tenant. See the \`keep\_persistence\` field on\
>   \`RegisterRequest\`.\
> \- \*\*Error opacity:\*\* registration failures (proxy errors,\
>   connection failures, FQDN issues, invalid token shape) are\
>   collapsed into a single generic \`500\` response — internal\
>   detail is captured server-side per CWE-209 to avoid leaking\
>   configuration to unauthenticated-ish callers.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `registration`

**POST** `/public_api/v1/register` (registerBroker)
Activate this broker against the Cortex tenant by consuming a registration token previously issued via the tenant-side `POST /public_api/v1/brokers/registration_token/` endpoint (see `broker-papi.yaml`). On success, the broker is registered and the response carries the broker's `device_id` (the `PLATFORM_ID` that subsequently identifies the broker in the tenant inventory). - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken). - **Idempotency:** idempotent by default — calling again with the same (or any) valid token while already registered returns the existing `device_id`. Set `enforced` to `true` to bypass this short-circuit and re-home the broker to a different tenant. - **Enforced mode:** `enforced: true` performs, in order, unregister → clear cached logs (skipped when `keep_persistence` is `true`) → registration. Cleared logs are permanently lost, the collector applets end stopped and deactivated, and the operation may run for several minutes. See the `enforced` field on `RegisterRequest`. - **Keep persistence:** with `enforced: true`, setting `keep_persistence` to `true` retains buffered logs and uploads them to the **new** tenant. See the `keep_persistence` field on `RegisterRequest`. - **Error opacity:** registration failures (proxy errors, connection failures, FQDN issues, invalid token shape) are collapsed into a single generic `500` response — internal detail is captured server-side per CWE-209 to avoid leaking configuration to unauthenticated-ish callers.
Request body (application/json, required): Carries the registration `token` issued by the tenant-side `generateRegistrationToken`, plus the optional `enforced` and `keep_persistence` flags.:
- `RegisterRequest`
Responses:
- 200: Broker registered (or already registered).
  - `RegisterSuccessResponse`
- 400: Pydantic validation failure (missing or empty `token`), or the token failed a structural validity check before the tenant call was made.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 500: Registration failed due to an internal error.
  - `PublicApiErrorResponse`
- 503: Enforced mode only. The takeover preamble did not complete, or another enforced registration is already running. Broker state depends on where the preamble stopped — check the registration state before retrying. Retryable.
  - header `Retry-After` (integer): Seconds to wait before retrying the request.
  - `PublicApiErrorResponse`

Schemas:
- `RegisterRequest` (object): Body for `registerBroker`. The `token` is opaque to the broker — pass through verbatim from the tenant-side `generateRegistrationToken`.
  - Body for `registerBroker`. The `token` is opaque to the broker — pass through verbatim from the tenant-side `generateRegistrationToken`.
  - `enforced` (boolean, default `false`): Opt in to **enforced (tenant-takeover) mode**. When `false` (the default) the endpoint behaves exactly as it always has, including the already-registered idempotency short-circuit. When `true` **and** the broker is already registered, the broker is first unregistered, then its locally cached logs are **permanently discarded** (unless `keep_persistence` is `true`), then the normal registration flow runs. After a successful enforced registration the collector applets are left **stopped and deactivated**; the newly-assigned tenant re-pushes their configuration via cloud sync. **Irreversible, with no dry-run.** If `true` is used while the broker is registered to the **same** tenant, registration fails and the broker is left unregistered; unless `keep_persistence` is `true`, its cached logs are gone too. Use `true` only when deliberately re-homing a broker to a **different** tenant. When `true` and the broker is **not** currently registered, the flag has no effect — nothing is unregistered and no cache is cleared.
  - `keep_persistence` (boolean, default `false`): Keep the broker's buffered logs during an enforced takeover. Only applies when `enforced` is `true` and the broker is already registered; otherwise silently ignored. When `true`, unregister still runs, but the message store and the dispatcher offline store are not cleared. Buffered logs are uploaded to the **new** tenant after registration. **Data ownership:** logs collected for the previous tenant are delivered to the new tenant.
  - `token` (string, required, minLength 1): Registration token previously issued by the tenant-side `POST /public_api/v1/brokers/registration_token/`.
- `RegisterSuccessResponse` (object): Success envelope for [`registerBroker`](#operation/registerBroker).
  - Success envelope for [`registerBroker`](#operation/registerBroker).
  - `reply` (`RegisterReply`)
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.
- `RegisterReply` (object): Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - `device_id` (string, required): Broker's `PLATFORM_ID` — the identifier the broker is known by in the tenant inventory. Use this with the tenant-side API to manage the broker from the cloud.
