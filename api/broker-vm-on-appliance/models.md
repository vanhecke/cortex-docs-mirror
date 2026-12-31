# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-on-appliance/models, xdr-api/broker-vm-on-appliance/models, cortex-cloud-api/broker-vm-on-appliance/models

## The PublicApiSuccessResponse object

Schemas:
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.

## The PublicApiErrorResponse object

Schemas:
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## The ResetInitialPasswordRequest object

Schemas:
- `ResetInitialPasswordRequest` (object): Body for `resetInitialPassword`. The `current_password` must match the factory default; the `new_password` is validated against Django's password policy server-side.
  - Body for `resetInitialPassword`. The `current_password` must match the factory default; the `new_password` is validated against Django's password policy server-side.
  - `current_password` (string password, required, minLength 1): The factory-default admin password.
  - `new_password` (string password, required, minLength 1): New admin password. Structural minimum is one character; Django's `AUTH_PASSWORD_VALIDATORS` enforce real strength rules and surface their failures as `400`.

## The GenerateTokenRequest object

Schemas:
- `GenerateTokenRequest` (object): Body for `generateToken`. The `password` is the current admin password (post-reset).
  - Body for `generateToken`. The `password` is the current admin password (post-reset).
  - `password` (string password, required, minLength 1): Current admin password (set via [`resetInitialPassword`](#operation/resetInitialPassword)).

## The GenerateTokenReply object

Schemas:
- `GenerateTokenReply` (object): Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - `api_key` (string, required): Opaque short-lived (10-minute TTL) Bearer token. **Returned once** — store it immediately.

## The GenerateTokenSuccessResponse object

Schemas:
- `GenerateTokenReply` (object): Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - Payload of the `generateToken` success response. The `api_key` is returned exactly once.
  - `api_key` (string, required): Opaque short-lived (10-minute TTL) Bearer token. **Returned once** — store it immediately.
- `GenerateTokenSuccessResponse` (object): Success envelope for [`generateToken`](#operation/generateToken).
  - Success envelope for [`generateToken`](#operation/generateToken).
  - `reply` (`GenerateTokenReply`)

## The RegisterRequest object

Schemas:
- `RegisterRequest` (object): Body for `registerBroker`. The `token` is opaque to the broker — pass through verbatim from the tenant-side `generateRegistrationToken`.
  - Body for `registerBroker`. The `token` is opaque to the broker — pass through verbatim from the tenant-side `generateRegistrationToken`.
  - `enforced` (boolean, default `false`): Opt in to **enforced (tenant-takeover) mode**. When `false` (the default) the endpoint behaves exactly as it always has, including the already-registered idempotency short-circuit. When `true` **and** the broker is already registered, the broker is first unregistered, then its locally cached logs are **permanently discarded** (unless `keep_persistence` is `true`), then the normal registration flow runs. After a successful enforced registration the collector applets are left **stopped and deactivated**; the newly-assigned tenant re-pushes their configuration via cloud sync. **Irreversible, with no dry-run.** If `true` is used while the broker is registered to the **same** tenant, registration fails and the broker is left unregistered; unless `keep_persistence` is `true`, its cached logs are gone too. Use `true` only when deliberately re-homing a broker to a **different** tenant. When `true` and the broker is **not** currently registered, the flag has no effect — nothing is unregistered and no cache is cleared.
  - `keep_persistence` (boolean, default `false`): Keep the broker's buffered logs during an enforced takeover. Only applies when `enforced` is `true` and the broker is already registered; otherwise silently ignored. When `true`, unregister still runs, but the message store and the dispatcher offline store are not cleared. Buffered logs are uploaded to the **new** tenant after registration. **Data ownership:** logs collected for the previous tenant are delivered to the new tenant.
  - `token` (string, required, minLength 1): Registration token previously issued by the tenant-side `POST /public_api/v1/brokers/registration_token/`.

## The RegisterReply object

Schemas:
- `RegisterReply` (object): Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - `device_id` (string, required): Broker's `PLATFORM_ID` — the identifier the broker is known by in the tenant inventory. Use this with the tenant-side API to manage the broker from the cloud.

## The RegisterSuccessResponse object

Schemas:
- `RegisterReply` (object): Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - Payload of the `registerBroker` success response. The `device_id` is the broker's `PLATFORM_ID` used by the tenant inventory.
  - `device_id` (string, required): Broker's `PLATFORM_ID` — the identifier the broker is known by in the tenant inventory. Use this with the tenant-side API to manage the broker from the cloud.
- `RegisterSuccessResponse` (object): Success envelope for [`registerBroker`](#operation/registerBroker).
  - Success envelope for [`registerBroker`](#operation/registerBroker).
  - `reply` (`RegisterReply`)

## The SetNetworkInterfaceRequest object

Schemas:
- `SetNetworkInterfaceRequest` (object): When `interface_type='static'`, both `address` and `netmask` must additionally be non-empty (enforced by Pydantic's `_static_requires_address` model validator).
  - When `interface_type='static'`, both `address` and `netmask` must additionally be non-empty (enforced by Pydantic's `_static_requires_address` model validator).
  - `address` (string, default ``): IPv4 address. Required when `interface_type='static'`.
  - `dns` (array of string, maxItems 8, default `[]`): DNS servers (up to 8 entries).
  - `gateway` (string, default ``): Default gateway. Optional; at most one gateway is allowed across all interfaces.
  - `interface_type` (string, required, enum: , dhcp, static): `''` disables the interface. `'dhcp'` enables DHCP. `'static'` requires `address` and `netmask`.
  - `is_admin` (boolean, default `false`): Whether this interface serves the broker's admin UI.
  - `name` (string, required, minLength 1, maxLength 64): Interface name (e.g., `eth0`, `eth1`).
  - `netmask` (string, default ``): IPv4 netmask. Required when `interface_type='static'`.

## The SetInternalSubnetRequest object

Schemas:
- `SetInternalSubnetRequest` (object): Body for `setInternalSubnet`. The `docker_subnet` is the parent address pool, not a single bridge subnet — see the endpoint description for pool semantics.
  - Body for `setInternalSubnet`. The `docker_subnet` is the parent address pool, not a single bridge subnet — see the endpoint description for pool semantics.
  - `docker_subnet` (string, required, minLength 1, maxLength 64): Parent address pool CIDR. Per-network bridges are carved from this pool at `parent_prefix + 2` width (e.g., a `/18` yields `/20` bridges).

## The SetProxyRequest object

Schemas:
- `SetProxyRequest` (object): `pwd` follows tristate semantics — omit (`null`) to preserve the stored password, set to `""` to clear it, set to a value to replace it. When `proxy_type` is non-empty, both `host` and `port` are required (cross-field rule, enforced server-side).
  - `pwd` follows tristate semantics — omit (`null`) to preserve the stored password, set to `""` to clear it, set to a value to replace it. When `proxy_type` is non-empty, both `host` and `port` are required (cross-field rule, enforced server-side).
  - `host` (string, default ``)
  - `port` (integer, minimum 1, maximum 65535)
  - `proxy_type` (string, required, enum: , http, socks4, socks5)
  - `pwd` (string password): Tristate: `null`/absent = keep existing, `""` = clear, `"value"` = set.
  - `user` (string, default ``)

## The SetNtpRequest object

Schemas:
- `SetNtpRequest` (object): Body for `setNtp`. Replaces the broker's NTP server list (between 1 and 10 entries).
  - Body for `setNtp`. Replaces the broker's NTP server list (between 1 and 10 entries).
  - `ntp` (array of string, required, minItems 1, maxItems 10) Items: Hostname or IP of an NTP server.

## The SetSslCertificateRequest object

Schemas:
- `SetSslCertificateRequest` (object): Body for `setSslCertificate`. The `ssl_key` and `ssl_cert` are base64-encoded PEM payloads, each capped at ~1.4 MiB encoded.
  - Body for `setSslCertificate`. The `ssl_key` and `ssl_cert` are base64-encoded PEM payloads, each capped at ~1.4 MiB encoded.
  - `ssl_cert` (string, required, minLength 1, maxLength 1500000): Base64-encoded PEM certificate chain (capped at ~1.4 MiB encoded).
  - `ssl_key` (string password, required, minLength 1, maxLength 1500000): Base64-encoded PEM private key (capped at ~1.4 MiB encoded).
  - `ssl_key_name` (string, maxLength 128, default ``): Optional display name for the certificate (max 128 chars).

## The SetTrustedCaRequest object

Schemas:
- `SetTrustedCaRequest` (object): Body for `setTrustedCa`. The `file` is a base64-encoded PEM CA bundle, capped at ~1.4 MiB encoded.
  - Body for `setTrustedCa`. The `file` is a base64-encoded PEM CA bundle, capped at ~1.4 MiB encoded.
  - `file` (string, required, minLength 1, maxLength 1500000): Base64-encoded PEM CA bundle (capped at ~1.4 MiB encoded).
