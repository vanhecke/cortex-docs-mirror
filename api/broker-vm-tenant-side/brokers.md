# Brokers
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-tenant-side/brokers, xdr-api/broker-vm-tenant-side/brokers, cortex-cloud-api/broker-vm-tenant-side/brokers

Manage the inventory of registered Broker VMs — list, edit, register new ones, remove, reboot, shutdown, upgrade. Endpoints in this tag operate on the broker as a whole, not on individual applets.

## List registered Broker VMs

> Return all brokers registered with the tenant, optionally filtered\
> by one or more \`device\_id\` and/or \`device\_name\` values supplied in\
> the request body.\
> \
> The response is a JSON array of broker records, each carrying the\
> broker identity (device\_id, name, FQDN, version), connectivity and\
> configuration status, resource usage (CPU, memory, disk), network\
> configuration (interfaces, subnet, proxy, NTP), policy\
> (auto-upgrade window, SSH access, SSL/CA certificates), and the\
> list of currently configured applets with their per-applet status\
> and metrics.\
> \
> \*\*No pagination today\*\* — the full list is returned in a single\
> response. Filters are applied server-side: \`device\_id\` by exact\
> match, and \`device\_name\` by shell-style wildcard (\`fnmatch\`,\
> case-insensitive when a \`\*\`/\`?\` wildcard is present) falling back\
> to exact match for values without wildcards.\
> \
> \*\*Filtered no-match returns \`null\`\*\* — when a filter is supplied\
> but no broker matches, the \`200\` body is JSON \`null\` (not \`\[]\`).\
> An unfiltered request always returns a JSON array.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[shared B0004 B0005]

Tag `brokers`

**GET** `/public_api/v1/brokers/` (getBrokers)
Request body (application/json): Optional filters.:
- `GetBrokersRequestParams`
Responses:
- 200: Brokers matching the request. An unfiltered request returns a JSON array (possibly empty). A filtered request that matches nothing returns JSON `null` — hence the schema is nullable.
  - `reply` (array of `BrokerDeviceInfo`, required)
- 400: Request validation failed. `errors` is present when the failure originates from Pydantic schema validation; otherwise only `description` is populated.
  - `PapiErrorEnvelope`
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

[only XSIAM XDR]

Schemas:
- `GetBrokersRequestParams` (object): Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - `request_data` (`GetBrokersFilters`)
- `BrokerDeviceInfo` (object): Full inventory record for a single registered broker.
  - Full inventory record for a single registered broker.
  - `all_interfaces` (array of string, required): IP addresses of every configured interface.
  - `apps` (array of `BrokerApp`, required): Currently configured applets and their per-applet status + metrics. Inactive applets are omitted.
  - `auto_upgrade` (`AutoUpgrade`)
  - `cluster_name` (string): Cluster the broker belongs to, or `null` if standalone.
  - `configuration_status` (string, required): Whether the broker's persisted configuration matches its applied configuration (e.g., `UP_TO_DATE`, `Configured`, `Misconfigured`).
  - `cpu_usage` (number float): Recent CPU usage as a percentage (0–100), or `null` if unavailable.
  - `device_id` (string, required): Unique identifier of the broker within the tenant.
  - `device_name` (string, required): Operator-supplied display name.
  - `disk_usage` (number float): Recent disk usage as a percentage (0–100), or `null` if unavailable.
  - `external_interface` (string, required): IP address of the broker's externally-facing interface.
  - `fqdn` (string, required): Broker's fully qualified domain name.
  - `internal_network_subnet` (string, required): Broker internal subnet CIDR.
  - `last_seen` (string): ISO 8601 UTC timestamp of the broker's last sync.
  - `memory_usage` (number float): Recent memory usage as a percentage (0–100), or `null` if unavailable.
  - `monitoring` (boolean, required): Whether monitoring metric collection is enabled.
  - `ntp_servers` (array of string, required): Configured NTP servers.
  - `proxy_server` (`ProxyServer`)
  - `ssh_access` (`SSHAccess`)
  - `ssl_server_certificates` (`SSLServerCertificates`)
  - `status` (string, required): Connectivity / lifecycle status of the broker (e.g., `CONNECTED`, `DISCONNECTED`, transitory states such as `IMPORT_CONFIG`).
  - `trusted_ca_certificate` (`TrustedCACertificate`)
  - `upgrade_time` (string): ISO 8601 UTC timestamp of the broker's last upgrade.
  - `version` (string, required): Broker VM platform version (e.g., `10.2.0`).
  - `web_ui_listening_port` (string): Port the broker web UI listens on, or `null`.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `AppError` (object): Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - `classification` (string, required, enum: Error, Warning)
  - `message` (string, required)
  - `timestamp` (string, required): ISO 8601 UTC timestamp.
- `AutoUpgrade` (object): Auto-upgrade policy as returned by `getBrokers`.
  - Auto-upgrade policy as returned by `getBrokers`.
  - `days_in_week` (array of string, items enum: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday): Day names the window applies, when `enabled` and a specific window is configured.
  - `enabled` (boolean, required)
  - `schedule` (string, enum: any, specific)
  - `schedule_from` (string): `HH:MM` start of window.
  - `schedule_to` (string): `HH:MM` end of window.
  - `timezone` (string)
- `BrokerApp` (object): Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - `errors` (array of `AppError`): Present when `status` is `WARNING` or `ERROR` and the applet surfaced one or more reason entries.
  - `name` (string, required)
  - `status` (string, required): Applet runtime status. Known values: `Connected`, `WARNING`, `ERROR`, `activating`, `deactivating`, `updating`.
- `GetBrokersFilters` (object): Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - `id` (array of string, items minLength 1): Exact-match filter on `device_id`.
  - `name` (array of string, items minLength 1): Filter on `device_name`. A value containing shell-style wildcards (`*`, `?`) is matched with `fnmatch` (case-insensitive); a value without wildcards is matched exactly (case-sensitive). Multiple values are OR-combined.
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
- `ProxyServer` (object): Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - `address` (string)
  - `port` (string)
  - `type` (string, required, enum: http, socks4, socks5): Proxy protocol.
  - `username` (string)
- `SSHAccess` (object): SSH access policy as returned by `getBrokers`.
  - SSH access policy as returned by `getBrokers`.
  - `ssh_public_keys` (array of string)
  - `type` (string, required, enum: enabled, disabled)
  - `welcome_message` (string)
- `SSLServerCertificates` (object): Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - `private_key` (string, required): Display name of the private-key file.
  - `server_certificate` (`ServerCertificate`, required)
- `ServerCertificate` (object): Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of certificate expiration.
  - `name` (string, required)
- `TrustedCACertificate` (object): Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of CA certificate expiration.
  - `name` (string, required)

[/only]

[only CLOUD]

Schemas:
- `GetBrokersRequestParams` (object): Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - `request_data` (`GetBrokersFilters`)
- `BrokerDeviceInfo` (object): Full inventory record for a single registered broker.
  - Full inventory record for a single registered broker.
  - `all_interfaces` (array of string, required): IP addresses of every configured interface.
  - `apps` (array of `BrokerApp`, required): Currently configured applets and their per-applet status + metrics. Inactive applets are omitted.
  - `auto_upgrade` (`AutoUpgrade`)
  - `cluster_name` (string): Cluster the broker belongs to, or `null` if standalone.
  - `configuration_status` (string, required): Whether the broker's persisted configuration matches its applied configuration (e.g., `UP_TO_DATE`, `Configured`, `Misconfigured`).
  - `cpu_usage` (number float): Recent CPU usage as a percentage (0–100), or `null` if unavailable.
  - `device_id` (string, required): Unique identifier of the broker within the tenant.
  - `device_name` (string, required): Operator-supplied display name.
  - `disk_usage` (number float): Recent disk usage as a percentage (0–100), or `null` if unavailable.
  - `external_interface` (string, required): IP address of the broker's externally-facing interface.
  - `fqdn` (string, required): Broker's fully qualified domain name.
  - `internal_network_subnet` (string, required): Broker internal subnet CIDR.
  - `last_seen` (string): ISO 8601 UTC timestamp of the broker's last sync.
  - `latest_os_updates_version` (string): Most recent OS-updates version the broker sees on its configured apt repository, in the same 12-character hex format as `os_updates_version`. When the two differ, an OS update is available and can be applied with [`osUpdateBroker`](#operation/osUpdateBroker). `null` for older brokers that don't report the field, or when the reported value isn't a valid 12-character hex string.
  - `memory_usage` (number float): Recent memory usage as a percentage (0–100), or `null` if unavailable.
  - `monitoring` (boolean, required): Whether monitoring metric collection is enabled.
  - `ntp_servers` (array of string, required): Configured NTP servers.
  - `os_updates_status` (string): OS-updates state derived by the tenant: `up_to_date` or `updates_available`. `null` for older brokers that don't report an OS-updates version.
  - `os_updates_version` (string): OS-updates version currently applied on the broker: a 12-character hex fingerprint (truncated SHA-256 of the apt repository's `InRelease` file). `null` for older brokers that don't report the field.
  - `proxy_server` (`ProxyServer`)
  - `ssh_access` (`SSHAccess`)
  - `ssl_server_certificates` (`SSLServerCertificates`)
  - `status` (string, required): Connectivity / lifecycle status of the broker (e.g., `CONNECTED`, `DISCONNECTED`, transitory states such as `IMPORT_CONFIG`).
  - `trusted_ca_certificate` (`TrustedCACertificate`)
  - `upgrade_time` (string): ISO 8601 UTC timestamp of the broker's last upgrade.
  - `version` (string, required): Broker VM platform version (e.g., `10.2.0`).
  - `web_ui_listening_port` (string): Port the broker web UI listens on, or `null`.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `AppError` (object): Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - `classification` (string, required, enum: Error, Warning)
  - `message` (string, required)
  - `timestamp` (string, required): ISO 8601 UTC timestamp.
- `AutoUpgrade` (object): Auto-upgrade policy as returned by `getBrokers`.
  - Auto-upgrade policy as returned by `getBrokers`.
  - `days_in_week` (array of string, items enum: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday): Day names the window applies, when `enabled` and a specific window is configured.
  - `enabled` (boolean, required)
  - `schedule` (string, enum: any, specific)
  - `schedule_from` (string): `HH:MM` start of window.
  - `schedule_to` (string): `HH:MM` end of window.
  - `timezone` (string)
- `BrokerApp` (object): Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - `errors` (array of `AppError`): Present when `status` is `WARNING` or `ERROR` and the applet surfaced one or more reason entries.
  - `name` (string, required)
  - `status` (string, required): Applet runtime status. Known values: `Connected`, `WARNING`, `ERROR`, `activating`, `deactivating`, `updating`.
- `GetBrokersFilters` (object): Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - `id` (array of string, items minLength 1): Exact-match filter on `device_id`.
  - `name` (array of string, items minLength 1): Filter on `device_name`. A value containing shell-style wildcards (`*`, `?`) is matched with `fnmatch` (case-insensitive); a value without wildcards is matched exactly (case-sensitive). Multiple values are OR-combined.
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
- `ProxyServer` (object): Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - `address` (string)
  - `port` (string)
  - `type` (string, required, enum: http, socks4, socks5): Proxy protocol.
  - `username` (string)
- `SSHAccess` (object): SSH access policy as returned by `getBrokers`.
  - SSH access policy as returned by `getBrokers`.
  - `ssh_public_keys` (array of string)
  - `type` (string, required, enum: enabled, disabled)
  - `welcome_message` (string)
- `SSLServerCertificates` (object): Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - `private_key` (string, required): Display name of the private-key file.
  - `server_certificate` (`ServerCertificate`, required)
- `ServerCertificate` (object): Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of certificate expiration.
  - `name` (string, required)
- `TrustedCACertificate` (object): Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of CA certificate expiration.
  - `name` (string, required)

[/only]

## Edit a Broker VM

> Apply configuration changes to a single broker. Any field omitted\
> from the request body is left unchanged. The endpoint returns an\
> \`action\_id\` for the asynchronous propagation of the change to the\
> broker; poll\
> \[\`getActionStatus\`]\(#operation/getActionStatus) to observe completion.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \### Mutually-exclusive concerns\
> \
> \- \`ssh\_keys\` entries must start with one of \`ssh-rsa\`,\
>   \`ssh-ed25519\`, \`ssh-dss\`, \`ecdsa-sha2-\` — otherwise \`400\`.\
> \- \`webui\_port\` must be an integer in \`\[1, 65535]\`.\
> \- \`internal\_network\` must be a valid CIDR.\
> \- When \`auto\_upgrade=true\` and \`upgrade\_window\` is provided with\
>   \`start\_time\` and \`end\_time\`, the window must be \*\*at least\
>   4 hours long\*\*.\
> \
> \### Notable error mappings\
> \
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`409 Conflict\` — broker is currently disconnected.\
> \- \`403 Forbidden\` — broker is a cluster member (edit the cluster\
>   configuration instead).

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/` (editBroker)
Apply configuration changes to a single broker. Any field omitted from the request body is left unchanged. The endpoint returns an `action_id` for the asynchronous propagation of the change to the broker; poll [`getActionStatus`](#operation/getActionStatus) to observe completion. **Required permission:** Data Broker > Broker Service > View/Edit. ### Mutually-exclusive concerns - `ssh_keys` entries must start with one of `ssh-rsa`, `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-` — otherwise `400`. - `webui_port` must be an integer in `[1, 65535]`. - `internal_network` must be a valid CIDR. - When `auto_upgrade=true` and `upgrade_window` is provided with `start_time` and `end_time`, the window must be **at least 4 hours long**. ### Notable error mappings - `404 Not Found` — `device_id` is unknown. - `409 Conflict` — broker is currently disconnected. - `403 Forbidden` — broker is a cluster member (edit the cluster configuration instead).
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Request body (application/json, required): Patch payload, nested inside `request_data` — every field is optional; omitted fields are left unchanged. See `EditBrokerFields` for the field set and per-field validation rules.:
- `EditBrokerRequestParams`
Responses:
- 201: Edit accepted; poll `action_id` for propagation status. The action typically moves `SUBMITTED` → `IN_PROGRESS` → `COMPLETED` within seconds.
  - `reply` (`EditBrokerResponse`, required)
- 400: Request validation failed. `errors` is present when the failure originates from Pydantic schema validation; otherwise only `description` is populated.
  - `PapiErrorEnvelope`
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `EditBrokerRequestParams` (object): Request body for [`editBroker`](#operation/editBroker). The patch fields are nested inside `request_data`.
  - Request body for [`editBroker`](#operation/editBroker). The patch fields are nested inside `request_data`.
  - `request_data` (`EditBrokerFields`, required)
- `EditBrokerResponse` (object): Acknowledgement of an accepted edit.
  - Acknowledgement of an accepted edit.
  - `action_id` (string, required): Opaque identifier (UUID) of the asynchronous action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `CustomCACertificate` (object): Custom trusted-CA certificate to install on the broker.
  - Custom trusted-CA certificate to install on the broker.
  - `cert` (string): PEM-encoded CA certificate chain.
  - `details` (string): Free-form description.
  - `name` (string): Display name for the certificate.
- `EditBrokerFields` (object): Patch for a single broker. Any field omitted from the body is left unchanged. Server-side validation rules are described per-field below.
  - Patch for a single broker. Any field omitted from the body is left unchanged. Server-side validation rules are described per-field below.
  - `allow_monitoring` (boolean): Whether the broker reports monitoring metrics.
  - `auto_upgrade` (boolean): Master switch for auto-upgrade. When `true`, `upgrade_window` should also be provided.
  - `broker_ui_password` (string password): New broker web-UI admin password (write-only; never returned by `getBrokers`).
  - `custom_ca` (`CustomCACertificate`)
  - `fqdn` (string): New fully qualified domain name.
  - `internal_network` (string): Internal network CIDR. Must parse as an IPv4 network.
  - `name` (string): New display name for the broker.
  - `ntp` (array of string, items minLength 1): List of NTP server hostnames or IPs.
  - `proxy` (`ProxyConfig`)
  - `ssh_enabled` (boolean): Whether SSH access to the broker is enabled.
  - `ssh_keys` (array of string, items minLength 1): Authorized SSH public keys. Each entry must start with one of `ssh-rsa`, `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-`.
  - `ssl_crt` (string): PEM-encoded server certificate (paired with `ssl_key`).
  - `ssl_crt_file_name` (string): Display name for the SSL certificate file.
  - `ssl_key` (string): PEM-encoded private key (paired with `ssl_crt`).
  - `ssl_key_file_name` (string): Display name for the SSL key file.
  - `upgrade_window` (`UpgradeWindow`)
  - `webui_port` (string): Port the broker's web UI listens on. Must parse as an integer in `[1, 65535]`.
  - `welcome_message` (string): SSH login banner.
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
- `ProxyConfig` (object): Broker outbound proxy configuration.
  - Broker outbound proxy configuration.
  - `host` (string): Proxy host. Empty string disables.
  - `pass` (string password): Proxy password (write-only).
  - `port` (string): Proxy port (string form, integer in `[1, 65535]`).
  - `type` (string, default `none`, enum: none, http, socks4, socks5): Proxy protocol (lowercase).
  - `user` (string): Proxy username.
- `UpgradeWindow` (object): Recurring maintenance window for auto-upgrade. Must be at least 4 hours long when both `start_time` and `end_time` are provided.
  - Recurring maintenance window for auto-upgrade. Must be at least 4 hours long when both `start_time` and `end_time` are provided.
  - `days` (array of ): Days of the week the window applies. Accepts ISO weekday integers (1=Monday … 7=Sunday) or English day names ("Monday", "Tuesday", …).
    - oneOf:
      - (integer, minimum 1, maximum 7)
      - (string, enum: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday)
  - `end_time` (string, pattern `^([01]\d|2[0-3]):[0-5]\d$`): `HH:MM` in 24-hour format.
  - `schedule` (string, enum: any, specific): `any` = window applies any time of day on `days`; `specific` = window bounded by `start_time`/`end_time`.
  - `start_time` (string, pattern `^([01]\d|2[0-3]):[0-5]\d$`): `HH:MM` in 24-hour format.
  - `timezone` (string): IANA timezone identifier (e.g., `UTC`, `Europe/Berlin`).

## Remove a Broker VM from the tenant

> Permanently de-register a broker. The broker is \*\*not\*\* uninstalled\
> from its host; it is simply removed from the tenant's inventory and\
> will be ignored by subsequent syncs.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`403 Forbidden\` — broker is a cluster member; remove it from the\
>   cluster first.

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/delete/` (removeBroker)
Permanently de-register a broker. The broker is **not** uninstalled from its host; it is simply removed from the tenant's inventory and will be ignored by subsequent syncs. **Required permission:** Data Broker > Broker Service > View/Edit. - `404 Not Found` — `device_id` is unknown. - `403 Forbidden` — broker is a cluster member; remove it from the cluster first.
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Broker removed.
  - `reply` (object, required): Empty object on success.
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## Generate a Broker VM registration token

> Issue a short-lived registration token to be used by a new Broker\
> VM during its first-time activation. The token is opaque to the\
> caller; pass it verbatim to the appliance's direct API\
> \`/public\_api/v1/register\` endpoint (see\
> \`broker-direct-papi.yaml\`).\
> \
> \*\*Not idempotent\*\* — each call produces a new token.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/registration_token/` (generateRegistrationToken)
Responses:
- 200: Token issued.
  - `reply` (`GenerateTokenResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `GenerateTokenResponse` (object): Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker's direct API `/public_api/v1/register` endpoint.
  - Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker's direct API `/public_api/v1/register` endpoint.
  - `token` (string, required, minLength 1): Opaque registration token. Pass verbatim to the appliance's direct API `/public_api/v1/register` endpoint.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## Reboot a Broker VM

> Request an asynchronous reboot of the broker's underlying operating\
> system. The endpoint returns immediately once the action is\
> enqueued; observe completion by inspecting the broker's status\
> through \[\`getBrokers\`]\(#operation/getBrokers) — \`status\` will\
> cycle through reconnect states.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`409 Conflict\` — broker is disconnected and cannot receive the action.\
> \
> The returned \`action\_id\` can also be polled via \[\`getActionStatus\`]\(#operation/getActionStatus).

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/reboot/` (rebootBroker)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Reboot accepted; poll `action_id` for completion status.
  - `reply` (`LifecycleActionResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

[only XSIAM XDR]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]

[only CLOUD]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]

## Shut down a Broker VM

> Request an asynchronous shutdown of the broker. The broker becomes\
> \`DISCONNECTED\` once the OS powers down and will require manual\
> intervention (or hypervisor automation) to come back online.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`409 Conflict\` — broker is already disconnected.\
> \
> The returned \`action\_id\` can also be polled via \[\`getActionStatus\`]\(#operation/getActionStatus).

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/shutdown/` (shutdownBroker)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Shutdown accepted; poll `action_id` for completion status.
  - `reply` (`LifecycleActionResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

[only XSIAM XDR]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]

[only CLOUD]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]

## Upgrade a Broker VM to the latest available version

> Trigger an asynchronous upgrade of the broker to the most recent\
> version available for its OS family. The broker will reboot one or\
> more times during the upgrade; observe progress via\
> \[\`getBrokers\`]\(#operation/getBrokers).\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`409 Conflict\` — broker is disconnected.\
> \
> The returned \`action\_id\` can also be polled via \[\`getActionStatus\`]\(#operation/getActionStatus).

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/upgrade/` (upgradeBroker)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Upgrade accepted; poll `action_id` for completion status.
  - `reply` (`LifecycleActionResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

[only XSIAM XDR]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]

[only CLOUD]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## Trigger an on-demand OS update on a Broker VM

> \*\*Disabled by default.\*\* This endpoint is gated behind the tenant\
> feature flag \`broker\_enable\_os\_updates\_on\_demand\`, which is off by\
> default. When the flag is disabled the request is rejected with\
> \`400 Bad Request\` before any action is enqueued.\
> \
> Enqueue an on-demand operating-system update on the broker. The\
> endpoint returns immediately once the action is dispatched to the\
> broker; the actual OS update runs out-of-band afterwards. The\
> returned \`action\_id\` tracks dispatch of the action, not the\
> OS-update outcome — poll it via\
> \[\`getActionStatus\`]\(#operation/getActionStatus) to observe dispatch\
> state. Use the \`os\_updates\_status\`, \`os\_updates\_version\` and\
> \`latest\_os\_updates\_version\` fields returned by\
> \[\`getBrokers\`]\(#operation/getBrokers) to see whether an update is\
> available and whether it has been applied.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.\
> \
> \- \`400 Bad Request\` — on-demand OS update is disabled for this tenant.\
> \- \`404 Not Found\` — \`device\_id\` is unknown.\
> \- \`409 Conflict\` — broker is disconnected and cannot receive the action.

[shared B0004 B0005]

Tag `brokers`

**POST** `/public_api/v1/brokers/{device_id}/os_update/` (osUpdateBroker)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: OS update accepted for dispatch. Poll `action_id` via `getActionStatus` to track dispatch — not the OS-update outcome itself.
  - `reply` (`LifecycleActionResponse`, required)
- 400: On-demand OS update is disabled for this tenant (feature flag `broker_enable_os_updates_on_demand` is off, the default).
  - `PapiErrorEnvelope`
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

[/only]
