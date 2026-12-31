# Network configuration
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-on-appliance/network-configuration, xdr-api/broker-vm-on-appliance/network-configuration, cortex-cloud-api/broker-vm-on-appliance/network-configuration

Configure the on-appliance network stack: physical interfaces, Docker internal subnet, outbound proxy, NTP servers, SSL serving certificate, trusted CA bundle. All six endpoints carry a 1/sec/IP rate limit and several are ⚠️ Operationally Dangerous (see per-operation descriptions).

## Configure (or disable) a physical network interface

> Configure a physical NIC on the broker:\
> \- \`interface\_type=''\` — disable the interface.\
> \- \`interface\_type='dhcp'\` — enable DHCP.\
> \- \`interface\_type='static'\` — enable static configuration\
>   (additionally requires \`address\` and \`netmask\`; \`gateway\`\
>   optional).\
> \
> ⚠️ Operationally Dangerous. A bad configuration can render the\
> VM unreachable. Console-recovery is required to undo a\
> misconfiguration.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/interface` (setNetworkInterface)
Configure a physical NIC on the broker: - `interface_type=''` — disable the interface. - `interface_type='dhcp'` — enable DHCP. - `interface_type='static'` — enable static configuration (additionally requires `address` and `netmask`; `gateway` optional). ⚠️ Operationally Dangerous. A bad configuration can render the VM unreachable. Console-recovery is required to undo a misconfiguration.
Request body (application/json, required): Carries the network-interface configuration (`interface_type`, `name`, `address`, `netmask`, `gateway`, `dns`, `is_admin`).:
- `SetNetworkInterfaceRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 409: Operation conflicts with the appliance's current state: subnet overlap with an existing physical interface, interface already configured the requested way, gateway already set on another interface, etc.
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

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
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Set the Docker internal subnet

> Replace the \*\*parent address pool\*\* used by Docker's per-network\
> allocator on the broker. Docker's allocator carves slices of\
> width \`parent\_prefix + DOCKER\_SUBNET\_ADDITIONAL\_BITS\` (currently\
> +2) from this pool — a \`/18\` parent therefore yields \`/20\`\
> per-network bridges. To leave room for more than one per-network\
> bridge, supply a parent prefix of \`/22\` or wider.\
> \
> ⚠️ Operationally Dangerous. The Docker daemon is restarted,\
> which restarts every container on the bridge network. Expect\
> \*\*30-60 seconds of broker-wide unavailability\*\* — including\
> this PAPI itself, which will return 502/connection-refused\
> during the window. Treat as fire-and-poll.\
> \
> A subnet that overlaps an existing physical interface is\
> rejected with \`409\`.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/internal_subnet` (setInternalSubnet)
Request body (application/json, required): Carries the parent CIDR (`docker_subnet`) used as Docker's per-network address pool.:
- `SetInternalSubnetRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 409: Operation conflicts with the appliance's current state: subnet overlap with an existing physical interface, interface already configured the requested way, gateway already set on another interface, etc.
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

Schemas:
- `SetInternalSubnetRequest` (object): Body for `setInternalSubnet`. The `docker_subnet` is the parent address pool, not a single bridge subnet — see the endpoint description for pool semantics.
  - Body for `setInternalSubnet`. The `docker_subnet` is the parent address pool, not a single bridge subnet — see the endpoint description for pool semantics.
  - `docker_subnet` (string, required, minLength 1, maxLength 64): Parent address pool CIDR. Per-network bridges are carved from this pool at `parent_prefix + 2` width (e.g., a `/18` yields `/20` bridges).
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Configure the outbound HTTP/SOCKS proxy

> Configure the outbound proxy used by all broker services for\
> upstream connectivity.\
> \
> \- \`proxy\_type=''\` disables the proxy.\
> \- When \`proxy\_type\` is set, \`host\` and \`port\` are required.\
> \- \`pwd\` follows tristate semantics:\
>   \- \*\*omitted / \`null\`\*\* — keep the existing stored password.\
>   \- \*\*\`""\`\*\* — clear the password.\
>   \- \*\*\`"value"\`\*\* — set the password to \`value\`.\
> \
> Side effect: triggers \`restart\_services\_and\_applets()\` — services\
> handling the in-flight API request are deliberately excluded so\
> the response can return cleanly.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/proxy` (setProxy)
Configure the outbound proxy used by all broker services for upstream connectivity. - `proxy_type=''` disables the proxy. - When `proxy_type` is set, `host` and `port` are required. - `pwd` follows tristate semantics: - **omitted / `null`** — keep the existing stored password. - **`""`** — clear the password. - **`"value"`** — set the password to `value`. Side effect: triggers `restart_services_and_applets()` — services handling the in-flight API request are deliberately excluded so the response can return cleanly.
Request body (application/json, required): Carries the outbound proxy configuration (`proxy_type`, `host`, `port`, `user`, `pwd`). See `pwd` tristate semantics in the operation description.:
- `SetProxyRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

Schemas:
- `SetProxyRequest` (object): `pwd` follows tristate semantics — omit (`null`) to preserve the stored password, set to `""` to clear it, set to a value to replace it. When `proxy_type` is non-empty, both `host` and `port` are required (cross-field rule, enforced server-side).
  - `pwd` follows tristate semantics — omit (`null`) to preserve the stored password, set to `""` to clear it, set to a value to replace it. When `proxy_type` is non-empty, both `host` and `port` are required (cross-field rule, enforced server-side).
  - `host` (string, default ``)
  - `port` (integer, minimum 1, maximum 65535)
  - `proxy_type` (string, required, enum: , http, socks4, socks5)
  - `pwd` (string password): Tristate: `null`/absent = keep existing, `""` = clear, `"value"` = set.
  - `user` (string, default ``)
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Replace the configured NTP servers

> Replace the broker's NTP server list. At least one entry is\
> required, at most \`MAX\_NTP\_SERVERS\` (10).\
> \
> \*\*Reachability is NOT pre-validated.\*\* Servers that are\
> unreachable from the broker are silently accepted (parity with\
> the WebUI). The broker reports NTP-sync failures through normal\
> monitoring channels.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/ntp` (setNtp)
Request body (application/json, required): Carries the replacement list of `ntp` servers (1..10 entries).:
- `SetNtpRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

Schemas:
- `SetNtpRequest` (object): Body for `setNtp`. Replaces the broker's NTP server list (between 1 and 10 entries).
  - Body for `setNtp`. Replaces the broker's NTP server list (between 1 and 10 entries).
  - `ntp` (array of string, required, minItems 1, maxItems 10) Items: Hostname or IP of an NTP server.
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Install a custom SSL serving certificate

> Install a custom private key + certificate-chain pair as the\
> broker's HTTPS serving identity (replacing the self-signed\
> default that ships with a fresh broker).\
> \
> Both \`ssl\_key\` and \`ssl\_cert\` are \*\*base64-encoded\*\* PEM\
> payloads. Each is capped at \`MAX\_BASE64\_CERT\_BYTES\` (\~1.4 MiB\
> encoded) to bound the body size.\
> \
> ⚠️ Operationally Dangerous. The nginx serving cert is\
> replaced; a malformed PEM may break HTTPS access (in-flight\
> sessions remain valid; the next handshake uses the new cert).

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/ssl_certificate` (setSslCertificate)
Request body (application/json, required): Carries base64-encoded PEM `ssl_key` + `ssl_cert` to install as the broker's HTTPS serving identity.:
- `SetSslCertificateRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

Schemas:
- `SetSslCertificateRequest` (object): Body for `setSslCertificate`. The `ssl_key` and `ssl_cert` are base64-encoded PEM payloads, each capped at ~1.4 MiB encoded.
  - Body for `setSslCertificate`. The `ssl_key` and `ssl_cert` are base64-encoded PEM payloads, each capped at ~1.4 MiB encoded.
  - `ssl_cert` (string, required, minLength 1, maxLength 1500000): Base64-encoded PEM certificate chain (capped at ~1.4 MiB encoded).
  - `ssl_key` (string password, required, minLength 1, maxLength 1500000): Base64-encoded PEM private key (capped at ~1.4 MiB encoded).
  - `ssl_key_name` (string, maxLength 128, default ``): Optional display name for the certificate (max 128 chars).
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.

## Install a custom trusted CA bundle

> Install a custom trusted-CA bundle on the broker so it trusts\
> certificates issued by an internal / private CA when reaching\
> out to upstream HTTPS services (proxies, SAML IdPs, syslog\
> secure\_TCP targets, etc.).\
> \
> \`file\` is a \*\*base64-encoded\*\* PEM CA bundle, capped at\
> \`MAX\_BASE64\_CA\_BYTES\` (\~1.4 MiB encoded).\
> \
> Returns \`500\` (not \`200\`) when \`update-ca-certificates\` fails on\
> the appliance.

Server: `https://{broker_host}`: The broker appliance's on-board HTTPS listener.
- `broker_host` (default `broker.example.local`): Operator-chosen hostname or IP of the Broker VM appliance. Replace with your broker's actual address.

Authentication:
- `PublicApiToken` (type http, scheme bearer, bearerFormat opaque): Short-lived (10-minute TTL) opaque API token issued by [`generateToken`](#operation/generateToken). Sent as `Authorization: Bearer <token>`. A token that expires mid-request does NOT abort the response (DRF authenticates once at request start).

Tag `network`

**POST** `/public_api/v1/network/trusted_ca` (setTrustedCa)
Request body (application/json, required): Carries a base64-encoded PEM CA bundle (`file`) to install as a custom trusted CA.:
- `SetTrustedCaRequest`
Responses:
- 200: Operation succeeded; response carries the empty envelope.
  - `PublicApiSuccessResponse`
- 400: Request body failed Pydantic validation, or a semantic validation check (CIDR shape, PEM well-formedness, ...) failed in the handler.
  - `PublicApiErrorResponse`
- 401: Missing, malformed, or expired Bearer token.
  - `PublicApiErrorResponse`
- 403: `InitialPasswordGateMiddleware` blocked the request because the factory-default admin password has not yet been replaced via [`resetInitialPassword`](#operation/resetInitialPassword).
  - `PublicApiErrorResponse`
- 429: Caller exceeded the per-IP rate limit on this endpoint (5/min on the two bootstrap endpoints, 1/sec on the six network endpoints).
  - `PublicApiErrorResponse`
- 500: Unexpected server-side failure; details captured in broker logs.
  - `PublicApiErrorResponse`

Schemas:
- `SetTrustedCaRequest` (object): Body for `setTrustedCa`. The `file` is a base64-encoded PEM CA bundle, capped at ~1.4 MiB encoded.
  - Body for `setTrustedCa`. The `file` is a base64-encoded PEM CA bundle, capped at ~1.4 MiB encoded.
  - `file` (string, required, minLength 1, maxLength 1500000): Base64-encoded PEM CA bundle (capped at ~1.4 MiB encoded).
- `PublicApiSuccessResponse` (object): Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - Canonical envelope for every successful (`2xx`) JSON response. Wraps the per-endpoint payload (or `null` when the operation carries no body content).
  - `reply` (): Endpoint-specific payload. Schema varies; see each operation's `200.content.schema`.
- `PublicApiErrorResponse` (object): Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - Canonical envelope for every error (`4xx`/`5xx`) JSON response.
  - `error` (string, required): Human-readable error message. Pydantic validation failures are rendered as `"<field>: <message>; <field>: <message>; ..."` (semicolon-separated) by `format_pydantic_errors`.
  - `reply` (): Always `null` on error responses. Present in the envelope to keep the JSON shape consistent with success responses.
