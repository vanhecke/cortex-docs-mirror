# Local log bundle
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-on-appliance/local-log-bundle, xdr-api/broker-vm-on-appliance/local-log-bundle, cortex-cloud-api/broker-vm-on-appliance/local-log-bundle

Synchronous on-appliance log-bundle stream. Distinct from the tenant-side asynchronous flow under `broker-papi.yaml`'s `logs` tag — that one is request → poll → download against the cloud, this one is a single POST that streams the bundle back as `application/octet-stream`.

## Stream the on-appliance log bundle

> Collect and stream the on-appliance log bundle back to the caller\
> as \`application/octet-stream\` (a gzipped tar archive).\
> \
> The collector is \*\*single-writer\*\*: only one bundle generation\
> runs at a time. A concurrent call returns \`503\` with\
> \`Retry-After: 60\`.\
> \
> \- \*\*Authentication:\*\* Bearer token from \[\`generateToken\`]\(#operation/generateToken).\
> \- \*\*DRF authenticates once\*\* at request start; a token that\
>   expires mid-stream does NOT abort the response.\
> \- \*\*Response is streamed\*\* — a downstream failure during\
>   collection (timeout, disk read error) surfaces as a truncated\
>   download, not as a clean \`500\`. Treat that case by inspecting\
>   the broker's request-level logs.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `logs`

**POST** `/public_api/v1/logs` (issueLogBundle)
Collect and stream the on-appliance log bundle back to the caller as `application/octet-stream` (a gzipped tar archive). The collector is **single-writer**: only one bundle generation runs at a time. A concurrent call returns `503` with `Retry-After: 60`. - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken). - **DRF authenticates once** at request start; a token that expires mid-stream does NOT abort the response. - **Response is streamed** — a downstream failure during collection (timeout, disk read error) surfaces as a truncated download, not as a clean `500`. Treat that case by inspecting the broker's request-level logs.
Responses:
- 200: Gzipped tar archive of the on-appliance log bundle.
  - header `Content-Disposition` (string): Attachment filename of the form `broker_log_<device_id>_<timestamp>.tar.gz`, where `device_id` is the broker's `PLATFORM_ID` (or `unknown` if not yet registered) and `timestamp` is rendered as `%b_%d_%Y_%H_%M_%S` (e.g. `May_17_2026_10_30_00`).
  - (string binary): Raw bytes of the gzipped tar archive.
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 500: Synchronous startup failure (e.g., Redis read error from `build_bundle_filename`, or pre-stream audit log emission failure). Streaming failures are NOT mapped to 500 — see the operation description.
  - `PublicApiErrorResponse`
- 503: Another log collection is in progress; back off and retry.
  - header `Retry-After` (integer): Seconds to wait before retrying.
  - `PublicApiErrorResponse`

Schemas:
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.
