# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-tenant-side/models, xdr-api/broker-vm-tenant-side/models, cortex-cloud-api/broker-vm-tenant-side/models

## The PapiErrorEnvelope object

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

## The PapiErrorResponse object

Schemas:
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## The PapiFieldError object

Schemas:
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## The BrokerActionStatus object

Schemas:
- `BrokerActionStatus` (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.
  - (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.

## The LifecycleActionResponse object

[only XSIAM XDR]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).

[/only]

[only CLOUD]

Schemas:
- `LifecycleActionResponse` (object): Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - Acknowledgement of an accepted lifecycle action (reboot, shutdown, upgrade, or os_update).
  - `action_id` (string, required): Opaque identifier of the asynchronous lifecycle action; poll [`getActionStatus`](#operation/getActionStatus).

[/only]

## The ImageType object

Schemas:
- `ImageType` (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.
  - (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.

## The GetBrokersRequestParams object

Schemas:
- `GetBrokersFilters` (object): Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - `id` (array of string, items minLength 1): Exact-match filter on `device_id`.
  - `name` (array of string, items minLength 1): Filter on `device_name`. A value containing shell-style wildcards (`*`, `?`) is matched with `fnmatch` (case-insensitive); a value without wildcards is matched exactly (case-sensitive). Multiple values are OR-combined.
- `GetBrokersRequestParams` (object): Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - Optional filters for [`getBrokers`](#operation/getBrokers). Omit the body (or send `{}`) to return every broker. Filters are nested inside `request_data`.
  - `request_data` (`GetBrokersFilters`)

## The GetBrokersFilters object

Schemas:
- `GetBrokersFilters` (object): Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - Filter fields carried inside `request_data` of `GetBrokersRequestParams`.
  - `id` (array of string, items minLength 1): Exact-match filter on `device_id`.
  - `name` (array of string, items minLength 1): Filter on `device_name`. A value containing shell-style wildcards (`*`, `?`) is matched with `fnmatch` (case-insensitive); a value without wildcards is matched exactly (case-sensitive). Multiple values are OR-combined.

## The EditBrokerRequestParams object

Schemas:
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
- `EditBrokerRequestParams` (object): Request body for [`editBroker`](#operation/editBroker). The patch fields are nested inside `request_data`.
  - Request body for [`editBroker`](#operation/editBroker). The patch fields are nested inside `request_data`.
  - `request_data` (`EditBrokerFields`, required)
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

## The EditBrokerFields object

Schemas:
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

## The ProxyConfig object

Schemas:
- `ProxyConfig` (object): Broker outbound proxy configuration.
  - Broker outbound proxy configuration.
  - `host` (string): Proxy host. Empty string disables.
  - `pass` (string password): Proxy password (write-only).
  - `port` (string): Proxy port (string form, integer in `[1, 65535]`).
  - `type` (string, default `none`, enum: none, http, socks4, socks5): Proxy protocol (lowercase).
  - `user` (string): Proxy username.

## The UpgradeWindow object

Schemas:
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

## The CustomCACertificate object

Schemas:
- `CustomCACertificate` (object): Custom trusted-CA certificate to install on the broker.
  - Custom trusted-CA certificate to install on the broker.
  - `cert` (string): PEM-encoded CA certificate chain.
  - `details` (string): Free-form description.
  - `name` (string): Display name for the certificate.

## The EditBrokerResponse object

Schemas:
- `EditBrokerResponse` (object): Acknowledgement of an accepted edit.
  - Acknowledgement of an accepted edit.
  - `action_id` (string, required): Opaque identifier (UUID) of the asynchronous action; poll [`getActionStatus`](#operation/getActionStatus).

## The GenerateTokenResponse object

Schemas:
- `GenerateTokenResponse` (object): Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker's direct API `/public_api/v1/register` endpoint.
  - Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker's direct API `/public_api/v1/register` endpoint.
  - `token` (string, required, minLength 1): Opaque registration token. Pass verbatim to the appliance's direct API `/public_api/v1/register` endpoint.

## The BrokerDeviceInfo object

[only XSIAM XDR]

Schemas:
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

## The ProxyServer object

Schemas:
- `ProxyServer` (object): Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - Outbound proxy currently configured on the broker, or `null` when no proxy is set (`type` was `none`/`disabled`/empty).
  - `address` (string)
  - `port` (string)
  - `type` (string, required, enum: http, socks4, socks5): Proxy protocol.
  - `username` (string)

## The AutoUpgrade object

Schemas:
- `AutoUpgrade` (object): Auto-upgrade policy as returned by `getBrokers`.
  - Auto-upgrade policy as returned by `getBrokers`.
  - `days_in_week` (array of string, items enum: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday): Day names the window applies, when `enabled` and a specific window is configured.
  - `enabled` (boolean, required)
  - `schedule` (string, enum: any, specific)
  - `schedule_from` (string): `HH:MM` start of window.
  - `schedule_to` (string): `HH:MM` end of window.
  - `timezone` (string)

## The SSHAccess object

Schemas:
- `SSHAccess` (object): SSH access policy as returned by `getBrokers`.
  - SSH access policy as returned by `getBrokers`.
  - `ssh_public_keys` (array of string)
  - `type` (string, required, enum: enabled, disabled)
  - `welcome_message` (string)

## The ServerCertificate object

Schemas:
- `ServerCertificate` (object): Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of certificate expiration.
  - `name` (string, required)

## The SSLServerCertificates object

Schemas:
- `SSLServerCertificates` (object): Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.
  - `private_key` (string, required): Display name of the private-key file.
  - `server_certificate` (`ServerCertificate`, required)
- `ServerCertificate` (object): Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of certificate expiration.
  - `name` (string, required)

## The TrustedCACertificate object

Schemas:
- `TrustedCACertificate` (object): Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.
  - `expires_on` (string, required): ISO 8601 UTC timestamp of CA certificate expiration.
  - `name` (string, required)

## The AppError object

Schemas:
- `AppError` (object): Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - `classification` (string, required, enum: Error, Warning)
  - `message` (string, required)
  - `timestamp` (string, required): ISO 8601 UTC timestamp.

## The BrokerApp object

Schemas:
- `AppError` (object): Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - Per-applet error or warning entry surfaced under `BrokerApp.errors`.
  - `classification` (string, required, enum: Error, Warning)
  - `message` (string, required)
  - `timestamp` (string, required): ISO 8601 UTC timestamp.
- `BrokerApp` (object): Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - Per-applet entry within a broker's `apps` list. `name` is the applet display name (e.g., `WEC`, `CSV`, `Network Mapper`); `status` reflects the applet runtime state. **Note:** additional metric fields are injected dynamically by the backend from each applet's own metrics class. They are not enumerated here because the set is open-ended per applet. Treat unknown fields as informational.
  - `errors` (array of `AppError`): Present when `status` is `WARNING` or `ERROR` and the applet surfaced one or more reason entries.
  - `name` (string, required)
  - `status` (string, required): Applet runtime status. Known values: `Connected`, `WARNING`, `ERROR`, `activating`, `deactivating`, `updating`.

## The ActionStatusResponse object

Schemas:
- `ActionStatusResponse` (object): Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.
  - Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.
  - `status` (`BrokerActionStatus`, required)
- `BrokerActionStatus` (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.
  - (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.

## The DownloadImageRequest object

Schemas:
- `DownloadImageRequest` (object): Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.
  - Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.
  - `request_data` (object, required)
    - `type` (`ImageType`, required)
- `ImageType` (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.
  - (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.

## The ImageDownloadInfo object

Schemas:
- `ImageDownloadInfo` (object): Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.
  - Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.
  - `download_url` (string uri, required): Short-lived signed URL for direct image download.
  - `file_name` (string, required): Suggested filename for the download.
  - `image_type` (`ImageType`, required)
  - `version` (string): Broker VM platform version embedded in the image.
- `ImageType` (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.
  - (string, enum: OVA, QCOW2, VHD, VHD_AZURE, VMDK): Hypervisor format of a Broker VM install image.

## The LogBundleGenerateResponse object

Schemas:
- `LogBundleGenerateResponse` (object): Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).
  - Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).
  - `code` (string, required, enum: LogRequestSubmitted, LogRequestAlreadyInProgress): `LogRequestSubmitted` — a new bundle request was enqueued. `LogRequestAlreadyInProgress` — a prior request is still in flight and was not duplicated.
  - `status` (boolean, required): Always `true` for this endpoint; reserved for parity with the legacy log-status payload.

## The LogBundleStatusResponse object

Schemas:
- `LogBundleStatusResponse` (object): Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.
  - Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.
  - `bundle_id` (string): Identifier of the collected bundle, of the form `LOGS-<device_id>-<epoch_ms>`. `null` until collection succeeds.
  - `code` (string, required, enum: LogRequestInProgress, LogRequestSucceeded, LogRequestTimedout, LogBundleCollectionInVMFailed): Status of the most recent log-bundle request. See the endpoint description for the meaning of each value.
  - `log_collection_time` (integer int64, required): Unix epoch timestamp, in milliseconds, of when the broker finished collecting the bundle. `null` when the bundle has not yet completed (or the request failed before completion).
  - `status` (boolean, required): `true` only when the bundle is ready for download (`LogRequestSucceeded`); `false` for in-progress and all failure states. Key off `code` rather than `status` to distinguish in-progress from failure.

## The AppletName object

Schemas:
- `AppletName` (string, enum: syslog, kafka, db, ftp, file, csv, wec, netflow, network_mapper, local_agent_settings): Closed set of supported PAPI applet identifiers. Each applet has its own request and response schema, keyed by this value.
  - (string, enum: syslog, kafka, db, ftp, file, csv, wec, netflow, network_mapper, local_agent_settings): Closed set of supported PAPI applet identifiers. Each applet has its own request and response schema, keyed by this value.

## The AppletDeactivateRequest object

Schemas:
- `AppletDeactivateRequest` (object): Optional body for [`deactivateApplet`](#operation/deactivateApplet). The body itself is optional; when absent or `save_config` is omitted, the broker preserves the applet's prior configuration so a later `activate` without a body restores it.
  - Optional body for [`deactivateApplet`](#operation/deactivateApplet). The body itself is optional; when absent or `save_config` is omitted, the broker preserves the applet's prior configuration so a later `activate` without a body restores it.
  - `save_config` (boolean, default `true`): `true` (default) — preserve the applet's current configuration for later reactivation. `false` — drop the configuration; a subsequent `activate` requires a full body.

## The DownloadWefCertRequest object

Schemas:
- `DownloadWefCertRequest` (object): Body for `downloadWefCert`. The `password` (min 5 chars, at least one special character), nested inside `request_data`, is the PFX export password.
  - Body for `downloadWefCert`. The `password` (min 5 chars, at least one special character), nested inside `request_data`, is the PFX export password.
  - `request_data` (object, required)
    - `password` (string password, required, minLength 5): Export password applied to the PFX archive returned to the caller. The password protects the embedded private key on the wire. Must be at least 5 characters and contain at least one special character.

## The CollectEvery object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)

## The SyslogNetworkSetting object

Schemas:
- `SyslogNetworkSetting` (object): A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - `format` (string, default `auto`, enum: auto, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.
  - `source_network` (string, default `Any`): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`). CIDR networks are canonicalized (host bits cleared) so semantically equal inputs collapse to a single key in the broker's internal mapping.
  - `vendor` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.

## The SyslogDataSource object

Schemas:
- `SyslogDataSource` (object): A syslog data source — a (protocol, port) binding with one or more `network_settings`. Cert material is required iff `protocol = "secure_TCP"`.
  - A syslog data source — a (protocol, port) binding with one or more `network_settings`. Cert material is required iff `protocol = "secure_TCP"`.
  - `ca_cert` (string): PEM-encoded CA bundle (optional for `secure_TCP`).
  - `min_tls_ver` (string, enum: 1.0, 1.2): Minimum TLS version (only meaningful for `secure_TCP`).
  - `network_settings` (array of `SyslogNetworkSetting`, minItems 1): At least one entry. Within a single data source, every `source_network` value must be unique.
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`): Numeric string in `[1, 65535]`.
  - `private_key` (string password): PEM-encoded private key (required for `secure_TCP`).
  - `protocol` (string, required, enum: udp, tcp, secure_TCP)
  - `server_cert` (string): PEM-encoded server certificate (required for `secure_TCP`).
- `SyslogNetworkSetting` (object): A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - `format` (string, default `auto`, enum: auto, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.
  - `source_network` (string, default `Any`): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`). CIDR networks are canonicalized (host bits cleared) so semantically equal inputs collapse to a single key in the broker's internal mapping.
  - `vendor` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.

## The SyslogConfig object

Schemas:
- `SyslogConfig` (object): Request body for the `syslog` applet. Every `(protocol, port)` pair must be unique across `syslog_data_sources`.
  - Request body for the `syslog` applet. Every `(protocol, port)` pair must be unique across `syslog_data_sources`.
  - `request_data` (object)
    - `syslog_data_sources` (array of `SyslogDataSource`, required, minItems 1)
- `SyslogDataSource` (object): A syslog data source — a (protocol, port) binding with one or more `network_settings`. Cert material is required iff `protocol = "secure_TCP"`.
  - A syslog data source — a (protocol, port) binding with one or more `network_settings`. Cert material is required iff `protocol = "secure_TCP"`.
  - `ca_cert` (string): PEM-encoded CA bundle (optional for `secure_TCP`).
  - `min_tls_ver` (string, enum: 1.0, 1.2): Minimum TLS version (only meaningful for `secure_TCP`).
  - `network_settings` (array of `SyslogNetworkSetting`, minItems 1): At least one entry. Within a single data source, every `source_network` value must be unique.
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`): Numeric string in `[1, 65535]`.
  - `private_key` (string password): PEM-encoded private key (required for `secure_TCP`).
  - `protocol` (string, required, enum: udp, tcp, secure_TCP)
  - `server_cert` (string): PEM-encoded server certificate (required for `secure_TCP`).
- `SyslogNetworkSetting` (object): A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - `format` (string, default `auto`, enum: auto, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.
  - `source_network` (string, default `Any`): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`). CIDR networks are canonicalized (host bits cleared) so semantically equal inputs collapse to a single key in the broker's internal mapping.
  - `vendor` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.

## The SyslogGetConfigResponse object

Schemas:
- `SyslogGetConfigResponse` (object): GET-config response for the `syslog` applet. Cert payloads (`server_cert`, `private_key`, `ca_cert`) are write-only and are intentionally omitted; `min_tls_ver` is echoed for `secure_TCP` entries so a GET → unmodified PUT round-trip preserves the stored TLS floor.
  - GET-config response for the `syslog` applet. Cert payloads (`server_cert`, `private_key`, `ca_cert`) are write-only and are intentionally omitted; `min_tls_ver` is echoed for `secure_TCP` entries so a GET → unmodified PUT round-trip preserves the stored TLS floor.
  - `applet` (string, required, enum: syslog)
  - `device_id` (string, required)
  - `syslog_data_sources` (array of object, required): May be empty if the applet has been activated with no rows yet.
    - `min_tls_ver` (string, enum: 1.0, 1.2)
    - `network_settings` (array of `SyslogNetworkSetting`, required)
    - `port` (string, required)
    - `protocol` (string, required, enum: udp, tcp, secure_TCP)
- `SyslogNetworkSetting` (object): A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - A single network-setting entry within a syslog data source — maps a source network to a vendor/product/format triple. All four fields are optional; defaults realize the “autodetect” sentinels (`"Any"` / `"auto"`).
  - `format` (string, default `auto`, enum: auto, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.
  - `source_network` (string, default `Any`): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`). CIDR networks are canonicalized (host bits cleared) so semantically equal inputs collapse to a single key in the broker's internal mapping.
  - `vendor` (string, default `auto`): ASCII alphanumerics, hyphens, and underscores only.

## The KafkaTopicCollection object

Schemas:
- `KafkaTopicCollection` (object): One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - `consumer_group` (string, default ``)
  - `log_format` (string, required, enum: JSON, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, required)
  - `topic_subscription_method` (string, default `list_topics`, enum: list_topics, REGEX): Topic selection strategy. Note the intentional mixed casing: `list_topics` (lowercase) subscribes to an explicit topic list, `REGEX` (uppercase) subscribes by regex pattern. These are the exact wire values accepted on input and returned on output.
  - `topics` (string, required): Topic list (when `topic_subscription_method=list_topics`) or regex pattern (when `topic_subscription_method=REGEX`). Free-form comma-separated string for the list variant.
  - `vendor` (string, required)

## The KafkaConnection object

Schemas:
- `KafkaConnection` (object): A single Kafka server connection within the `kafka` applet config. `ssl` requires `broker_cert` and `private_key`; `sasl` requires `username` and `password`.
  - A single Kafka server connection within the `kafka` applet config. `ssl` requires `broker_cert` and `private_key`; `sasl` requires `username` and `password`.
  - `auth_method` (string, required, enum: noauth, ssl, sasl)
  - `bootstrap_server_list` (string, required): Comma-separated `host:port` Kafka bootstrap servers.
  - `broker_cert` (string): Base64-encoded broker certificate (PEM). Required for `ssl`.
  - `ca_cert` (string): Base64-encoded CA certificate (PEM). Optional.
  - `description` (string, default ``)
  - `password` (string password): SASL password (required for `sasl`).
  - `private_key` (string password): Base64-encoded private key (PEM). Required for `ssl`.
  - `topics_collection` (array of `KafkaTopicCollection`, required, minItems 1)
  - `username` (string): SASL username (required for `sasl`).
- `KafkaTopicCollection` (object): One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - `consumer_group` (string, default ``)
  - `log_format` (string, required, enum: JSON, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, required)
  - `topic_subscription_method` (string, default `list_topics`, enum: list_topics, REGEX): Topic selection strategy. Note the intentional mixed casing: `list_topics` (lowercase) subscribes to an explicit topic list, `REGEX` (uppercase) subscribes by regex pattern. These are the exact wire values accepted on input and returned on output.
  - `topics` (string, required): Topic list (when `topic_subscription_method=list_topics`) or regex pattern (when `topic_subscription_method=REGEX`). Free-form comma-separated string for the list variant.
  - `vendor` (string, required)

## The KafkaConfig object

Schemas:
- `KafkaConfig` (object): Request body for the `kafka` applet — wraps a non-empty list of Kafka server connections.
  - Request body for the `kafka` applet — wraps a non-empty list of Kafka server connections.
  - `request_data` (object)
    - `kafka_connection` (array of `KafkaConnection`, required, minItems 1)
- `KafkaConnection` (object): A single Kafka server connection within the `kafka` applet config. `ssl` requires `broker_cert` and `private_key`; `sasl` requires `username` and `password`.
  - A single Kafka server connection within the `kafka` applet config. `ssl` requires `broker_cert` and `private_key`; `sasl` requires `username` and `password`.
  - `auth_method` (string, required, enum: noauth, ssl, sasl)
  - `bootstrap_server_list` (string, required): Comma-separated `host:port` Kafka bootstrap servers.
  - `broker_cert` (string): Base64-encoded broker certificate (PEM). Required for `ssl`.
  - `ca_cert` (string): Base64-encoded CA certificate (PEM). Optional.
  - `description` (string, default ``)
  - `password` (string password): SASL password (required for `sasl`).
  - `private_key` (string password): Base64-encoded private key (PEM). Required for `ssl`.
  - `topics_collection` (array of `KafkaTopicCollection`, required, minItems 1)
  - `username` (string): SASL username (required for `sasl`).
- `KafkaTopicCollection` (object): One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - `consumer_group` (string, default ``)
  - `log_format` (string, required, enum: JSON, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, required)
  - `topic_subscription_method` (string, default `list_topics`, enum: list_topics, REGEX): Topic selection strategy. Note the intentional mixed casing: `list_topics` (lowercase) subscribes to an explicit topic list, `REGEX` (uppercase) subscribes by regex pattern. These are the exact wire values accepted on input and returned on output.
  - `topics` (string, required): Topic list (when `topic_subscription_method=list_topics`) or regex pattern (when `topic_subscription_method=REGEX`). Free-form comma-separated string for the list variant.
  - `vendor` (string, required)

## The KafkaGetConfigResponse object

Schemas:
- `KafkaGetConfigResponse` (object): GET-config response for the `kafka` applet. `password` and `private_key` are write-only and are omitted from the response.
  - GET-config response for the `kafka` applet. `password` and `private_key` are write-only and are omitted from the response.
  - `applet` (string, required, enum: kafka)
  - `device_id` (string, required)
  - `kafka_connection` (array of object, required)
    - `auth_method` (string, required, enum: noauth, ssl, sasl)
    - `bootstrap_server_list` (string, required)
    - `broker_cert` (string)
    - `ca_cert` (string)
    - `description` (string, default ``)
    - `topics_collection` (array of `KafkaTopicCollection`, required)
    - `username` (string)
- `KafkaTopicCollection` (object): One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.
  - `consumer_group` (string, default ``)
  - `log_format` (string, required, enum: JSON, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `product` (string, required)
  - `topic_subscription_method` (string, default `list_topics`, enum: list_topics, REGEX): Topic selection strategy. Note the intentional mixed casing: `list_topics` (lowercase) subscribes to an explicit topic list, `REGEX` (uppercase) subscribes by regex pattern. These are the exact wire values accepted on input and returned on output.
  - `topics` (string, required): Topic list (when `topic_subscription_method=list_topics`) or regex pattern (when `topic_subscription_method=REGEX`). Free-form comma-separated string for the list variant.
  - `vendor` (string, required)

## The DbQueryConf object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `DbQueryConf` (object): A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - `collect_every` (`CollectEvery`, required)
  - `product` (string)
  - `retrieval_value` (string)
  - `rising_column` (string)
  - `sql_query` (string, required)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `target_dataset` (string)
  - `unique_ids` (string)
  - `vendor` (string)

## The DbServerEntry object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `DbQueryConf` (object): A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - `collect_every` (`CollectEvery`, required)
  - `product` (string)
  - `retrieval_value` (string)
  - `rising_column` (string)
  - `sql_query` (string, required)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `target_dataset` (string)
  - `unique_ids` (string)
  - `vendor` (string)
- `DbServerEntry` (object): A single database connection. `database` is required for every driver except `Oracle`, which uses `service_name` instead.
  - A single database connection. `database` is required for every driver except `Oracle`, which uses `service_name` instead.
  - `authentication_method` (string, default `SQL Server`, enum: SQL Server, Kerberos, Kerberos / NTLM): MSSQL-only. Any non-default value requires `connection=MSSQL`. `Kerberos` requires `username` in UPN form (`user@REALM`); `Kerberos / NTLM` accepts UPN or `DOMAIN\user`.
  - `connection` (string, required, enum: MySQL, PostgreSQL, MSSQL, Oracle): Database driver.
  - `database` (string)
  - `database_query` (array of `DbQueryConf`, required, minItems 1)
  - `description` (string, default ``)
  - `enable_ssl` (boolean, default `false`)
  - `host` (string, required)
  - `password` (string password, required)
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `service_name` (string): Required (and `database` must be unset) when `connection=Oracle`.
  - `username` (string, required)

## The DbCollectorConfig object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `DbCollectorConfig` (object): Request body for the `db` applet — wraps a non-empty list of database server entries (`database_connection`).
  - Request body for the `db` applet — wraps a non-empty list of database server entries (`database_connection`).
  - `request_data` (object)
    - `database_connection` (array of `DbServerEntry`, required, minItems 1)
- `DbQueryConf` (object): A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - `collect_every` (`CollectEvery`, required)
  - `product` (string)
  - `retrieval_value` (string)
  - `rising_column` (string)
  - `sql_query` (string, required)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `target_dataset` (string)
  - `unique_ids` (string)
  - `vendor` (string)
- `DbServerEntry` (object): A single database connection. `database` is required for every driver except `Oracle`, which uses `service_name` instead.
  - A single database connection. `database` is required for every driver except `Oracle`, which uses `service_name` instead.
  - `authentication_method` (string, default `SQL Server`, enum: SQL Server, Kerberos, Kerberos / NTLM): MSSQL-only. Any non-default value requires `connection=MSSQL`. `Kerberos` requires `username` in UPN form (`user@REALM`); `Kerberos / NTLM` accepts UPN or `DOMAIN\user`.
  - `connection` (string, required, enum: MySQL, PostgreSQL, MSSQL, Oracle): Database driver.
  - `database` (string)
  - `database_query` (array of `DbQueryConf`, required, minItems 1)
  - `description` (string, default ``)
  - `enable_ssl` (boolean, default `false`)
  - `host` (string, required)
  - `password` (string password, required)
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `service_name` (string): Required (and `database` must be unset) when `connection=Oracle`.
  - `username` (string, required)

## The DbCollectorGetConfigResponse object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `DbCollectorGetConfigResponse` (object): GET-config response for the `db` applet. `password` is write-only and is omitted from the response.
  - GET-config response for the `db` applet. `password` is write-only and is omitted from the response.
  - `applet` (string, required, enum: db)
  - `database_connection` (array of object, required)
    - `authentication_method` (string, default `SQL Server`, enum: SQL Server, Kerberos, Kerberos / NTLM): MSSQL-only. See request schema for cross-field rules.
    - `connection` (string, required, enum: MySQL, PostgreSQL, MSSQL, Oracle)
    - `database` (string)
    - `database_query` (array of `DbQueryConf`)
    - `description` (string, default ``)
    - `enable_ssl` (boolean, default `false`)
    - `host` (string, required)
    - `port` (string, required)
    - `service_name` (string)
    - `username` (string, required)
  - `device_id` (string, required)
  - `mssql_supported_authentication_methods` (array of string): Capability hint. Populated by brokers that support the MSSQL authentication-method dropdown (>= 32.0.0); `null` on down-level brokers.
- `DbQueryConf` (object): A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - A single database query within a `db` server entry. Fields are conditionally required by `storage_method`: - `append` (default) — requires `rising_column`, `retrieval_value`, `vendor`, `product`; rejects `target_dataset`. - `replace` — requires `target_dataset`; rejects the four append-only fields.
  - `collect_every` (`CollectEvery`, required)
  - `product` (string)
  - `retrieval_value` (string)
  - `rising_column` (string)
  - `sql_query` (string, required)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `target_dataset` (string)
  - `unique_ids` (string)
  - `vendor` (string)

## The FtpSettings object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FtpSettings` (object): Per-server FTP scan settings (always batch mode for FTP).
  - Per-server FTP scan settings (always batch mode for FTP).
  - `after_files_uploaded` (string, required, enum: rename, delete): Action to take after a file has been uploaded. When `rename`, `suffix` is required.
  - `collect_every` (`CollectEvery`, required)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `num_lines_to_skip` (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
    - oneOf:
      - (integer, minimum 0)
      - (string, pattern `^[0-9]+$`)
    - (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
  - `product` (string, required)
  - `suffix` (string)
  - `vendor` (string, required)

## The FtpConnection object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FtpConnection` (object): A single FTP / SFTP / FTPS server connection within the `ftp` applet config. SFTP servers may authenticate with either `password` or `private_key`.
  - A single FTP / SFTP / FTPS server connection within the `ftp` applet config. SFTP servers may authenticate with either `password` or `private_key`.
  - `auth_method` (string, required, enum: FTP, SFTP, FTPS)
  - `description` (string, default ``)
  - `folder_path` (string, required)
  - `ftp_settings` (required): Per-server scan settings. The wire accepts a single object or a one-element list — the backend normalizes either to a single-element list.
    - oneOf:
      - `FtpSettings`
      - (array of `FtpSettings`, minItems 1)
    - (): Per-server scan settings. The wire accepts a single object or a one-element list — the backend normalizes either to a single-element list.
  - `host` (string, required)
  - `password` (string password): Required for `FTP` / `FTPS` and for `SFTP` when no `private_key` is provided.
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `private_key` (string password): PEM-encoded SSH private key (mutually exclusive with `password` for `SFTP`).
  - `recursive` (string, required, enum: yes, no)
  - `username` (string, required)
- `FtpSettings` (object): Per-server FTP scan settings (always batch mode for FTP).
  - Per-server FTP scan settings (always batch mode for FTP).
  - `after_files_uploaded` (string, required, enum: rename, delete): Action to take after a file has been uploaded. When `rename`, `suffix` is required.
  - `collect_every` (`CollectEvery`, required)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `num_lines_to_skip` (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
    - oneOf:
      - (integer, minimum 0)
      - (string, pattern `^[0-9]+$`)
    - (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
  - `product` (string, required)
  - `suffix` (string)
  - `vendor` (string, required)

## The FtpConfig object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FtpConfig` (object): Request body for the `ftp` applet — wraps a non-empty list of FTP / SFTP / FTPS server connections.
  - Request body for the `ftp` applet — wraps a non-empty list of FTP / SFTP / FTPS server connections.
  - `request_data` (object)
    - `ftp_connection` (array of `FtpConnection`, required, minItems 1)
- `FtpConnection` (object): A single FTP / SFTP / FTPS server connection within the `ftp` applet config. SFTP servers may authenticate with either `password` or `private_key`.
  - A single FTP / SFTP / FTPS server connection within the `ftp` applet config. SFTP servers may authenticate with either `password` or `private_key`.
  - `auth_method` (string, required, enum: FTP, SFTP, FTPS)
  - `description` (string, default ``)
  - `folder_path` (string, required)
  - `ftp_settings` (required): Per-server scan settings. The wire accepts a single object or a one-element list — the backend normalizes either to a single-element list.
    - oneOf:
      - `FtpSettings`
      - (array of `FtpSettings`, minItems 1)
    - (): Per-server scan settings. The wire accepts a single object or a one-element list — the backend normalizes either to a single-element list.
  - `host` (string, required)
  - `password` (string password): Required for `FTP` / `FTPS` and for `SFTP` when no `private_key` is provided.
  - `port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `private_key` (string password): PEM-encoded SSH private key (mutually exclusive with `password` for `SFTP`).
  - `recursive` (string, required, enum: yes, no)
  - `username` (string, required)
- `FtpSettings` (object): Per-server FTP scan settings (always batch mode for FTP).
  - Per-server FTP scan settings (always batch mode for FTP).
  - `after_files_uploaded` (string, required, enum: rename, delete): Action to take after a file has been uploaded. When `rename`, `suffix` is required.
  - `collect_every` (`CollectEvery`, required)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `num_lines_to_skip` (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
    - oneOf:
      - (integer, minimum 0)
      - (string, pattern `^[0-9]+$`)
    - (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
  - `product` (string, required)
  - `suffix` (string)
  - `vendor` (string, required)

## The FtpGetConfigResponse object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FtpGetConfigResponse` (object): GET-config response for the `ftp` applet. The `password` and `private_key` on each connection are omitted (write-only).
  - GET-config response for the `ftp` applet. The `password` and `private_key` on each connection are omitted (write-only).
  - `applet` (string, required, enum: ftp)
  - `device_id` (string, required)
  - `ftp_connection` (array of object, required)
    - `auth_method` (string, required, enum: FTP, SFTP, FTPS)
    - `description` (string, default ``)
    - `folder_path` (string, required)
    - `ftp_settings` (array of `FtpSettings`, required)
    - `host` (string, required)
    - `port` (string, required)
    - `recursive` (string, required, enum: yes, no)
    - `username` (string, required)
- `FtpSettings` (object): Per-server FTP scan settings (always batch mode for FTP).
  - Per-server FTP scan settings (always batch mode for FTP).
  - `after_files_uploaded` (string, required, enum: rename, delete): Action to take after a file has been uploaded. When `rename`, `suffix` is required.
  - `collect_every` (`CollectEvery`, required)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `num_lines_to_skip` (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
    - oneOf:
      - (integer, minimum 0)
      - (string, pattern `^[0-9]+$`)
    - (default `0`): Header lines to skip. Accepted as int or numeric string per the request validator.
  - `product` (string, required)
  - `suffix` (string)
  - `vendor` (string, required)

## The FileSettings object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FileSettings` (object): Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - `after_files_uploaded` (string, enum: rename, delete): Only meaningful when `mode=batch`.
  - `collect_every` (`CollectEvery`)
  - `consumer_group` (string, default ``)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `mode` (string, required, default `tail`, enum: tail, batch)
  - `num_lines_to_skip` (integer, minimum 0, default `0`)
  - `product` (string)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `suffix` (string)
  - `target_dataset` (string)
  - `vendor` (string)

## The SharedFolderConnection object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FileSettings` (object): Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - `after_files_uploaded` (string, enum: rename, delete): Only meaningful when `mode=batch`.
  - `collect_every` (`CollectEvery`)
  - `consumer_group` (string, default ``)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `mode` (string, required, default `tail`, enum: tail, batch)
  - `num_lines_to_skip` (integer, minimum 0, default `0`)
  - `product` (string)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `suffix` (string)
  - `target_dataset` (string)
  - `vendor` (string)
- `SharedFolderConnection` (object): A single shared-folder (CIFS/NFS) connection within the `file` applet config.
  - A single shared-folder (CIFS/NFS) connection within the `file` applet config.
  - `description` (string, default ``)
  - `file_settings` (required)
    - oneOf:
      - `FileSettings`
      - (array of `FileSettings`, minItems 1)
  - `folder_path` (string, required)
  - `password` (string password, required)
  - `recursive` (boolean, required)
  - `username` (string, required)

## The FileConfig object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FileConfig` (object): Request body for the `file` (generic shared-folder Log Collector) applet — wraps a non-empty list of shared-folder connections.
  - Request body for the `file` (generic shared-folder Log Collector) applet — wraps a non-empty list of shared-folder connections.
  - `request_data` (object)
    - `shared_folder_connection` (array of `SharedFolderConnection`, required, minItems 1)
- `FileSettings` (object): Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - `after_files_uploaded` (string, enum: rename, delete): Only meaningful when `mode=batch`.
  - `collect_every` (`CollectEvery`)
  - `consumer_group` (string, default ``)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `mode` (string, required, default `tail`, enum: tail, batch)
  - `num_lines_to_skip` (integer, minimum 0, default `0`)
  - `product` (string)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `suffix` (string)
  - `target_dataset` (string)
  - `vendor` (string)
- `SharedFolderConnection` (object): A single shared-folder (CIFS/NFS) connection within the `file` applet config.
  - A single shared-folder (CIFS/NFS) connection within the `file` applet config.
  - `description` (string, default ``)
  - `file_settings` (required)
    - oneOf:
      - `FileSettings`
      - (array of `FileSettings`, minItems 1)
  - `folder_path` (string, required)
  - `password` (string password, required)
  - `recursive` (boolean, required)
  - `username` (string, required)

## The FileGetConfigResponse object

Schemas:
- `CollectEvery` (object): Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - Batch-mode collection schedule. `number` is a positive-integer string; `units` selects the time unit.
  - `number` (string, required, pattern `^[1-9][0-9]*$`): Positive integer as a string (e.g., `"15"`).
  - `units` (string, required, enum: seconds, minutes, hours)
- `FileGetConfigResponse` (object): GET-config response for the `file` applet. The `password` on each shared-folder connection is omitted (write-only).
  - GET-config response for the `file` applet. The `password` on each shared-folder connection is omitted (write-only).
  - `applet` (string, required, enum: file)
  - `device_id` (string, required)
  - `shared_folder_connection` (array of object, required)
    - `description` (string, default ``)
    - `file_settings` (array of `FileSettings`, required)
    - `folder_path` (string, required)
    - `recursive` (boolean, required)
    - `username` (string, required)
- `FileSettings` (object): Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - Per-file scan configuration within a shared-folder entry of the `file` applet. `mode=tail` requires `vendor` and `product`; `mode=batch` requires `collect_every` and (when `after_files_uploaded=rename`) `suffix`.
  - `after_files_uploaded` (string, enum: rename, delete): Only meaningful when `mode=batch`.
  - `collect_every` (`CollectEvery`)
  - `consumer_group` (string, default ``)
  - `exclude` (string, default ``)
  - `include` (string, required): Glob (or comma-separated list) of files to include.
  - `log_format` (string, required, enum: JSON, CSV, TSV, PSV, CEF, LEEF, CISCO, CORELIGHT, RAW)
  - `mode` (string, required, default `tail`, enum: tail, batch)
  - `num_lines_to_skip` (integer, minimum 0, default `0`)
  - `product` (string)
  - `storage_method` (string, default `append`, enum: append, replace)
  - `suffix` (string)
  - `target_dataset` (string)
  - `vendor` (string)

## The MounterFolder object

Schemas:
- `MounterFolder` (object): A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - `description` (string, default ``)
  - `folder_path` (string, required)
  - `password` (string password, default ``)
  - `recursive` (string, default `no`, enum: yes, no)
  - `username` (string, default ``)

## The MonitoredCsvFile object

Schemas:
- `MonitoredCsvFile` (object): A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - `exclude` (string, default ``)
  - `files` (string, required): Glob (or comma-separated list) of files to monitor.
  - `folder` (string, required): Must reference one of `mounter_folders[].folder_path`.
  - `tags` (string, default ``)
  - `target_dataset` (string, required)

## The CsvParameters object

Schemas:
- `CsvParameters` (object): Inner container for the `csv` applet — joins mounter folders with the monitored CSV files that scan them.
  - Inner container for the `csv` applet — joins mounter folders with the monitored CSV files that scan them.
  - `monitored_csv_files` (array of `MonitoredCsvFile`, required, minItems 1)
  - `mounter_folders` (array of `MounterFolder`, required, minItems 1)
- `MonitoredCsvFile` (object): A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - `exclude` (string, default ``)
  - `files` (string, required): Glob (or comma-separated list) of files to monitor.
  - `folder` (string, required): Must reference one of `mounter_folders[].folder_path`.
  - `tags` (string, default ``)
  - `target_dataset` (string, required)
- `MounterFolder` (object): A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - `description` (string, default ``)
  - `folder_path` (string, required)
  - `password` (string password, default ``)
  - `recursive` (string, default `no`, enum: yes, no)
  - `username` (string, default ``)

## The CsvConfig object

Schemas:
- `CsvConfig` (object): Request body for the `csv` applet — wraps `csv_parameters` (mounter folders + monitored CSV files).
  - Request body for the `csv` applet — wraps `csv_parameters` (mounter folders + monitored CSV files).
  - `request_data` (object)
    - `csv_parameters` (`CsvParameters`, required)
- `CsvParameters` (object): Inner container for the `csv` applet — joins mounter folders with the monitored CSV files that scan them.
  - Inner container for the `csv` applet — joins mounter folders with the monitored CSV files that scan them.
  - `monitored_csv_files` (array of `MonitoredCsvFile`, required, minItems 1)
  - `mounter_folders` (array of `MounterFolder`, required, minItems 1)
- `MonitoredCsvFile` (object): A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - `exclude` (string, default ``)
  - `files` (string, required): Glob (or comma-separated list) of files to monitor.
  - `folder` (string, required): Must reference one of `mounter_folders[].folder_path`.
  - `tags` (string, default ``)
  - `target_dataset` (string, required)
- `MounterFolder` (object): A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - A CIFS / NFS mount target. For CIFS / SMB shares both `username` and `password` are required (the masked sentinel `******` is accepted to round-trip a GET → modified PUT without re-supplying the password). NFS shares may omit both.
  - `description` (string, default ``)
  - `folder_path` (string, required)
  - `password` (string password, default ``)
  - `recursive` (string, default `no`, enum: yes, no)
  - `username` (string, default ``)

## The CsvGetConfigResponse object

Schemas:
- `CsvGetConfigResponse` (object): GET-config response for the `csv` applet. The `password` field on each mounter is omitted (write-only).
  - GET-config response for the `csv` applet. The `password` field on each mounter is omitted (write-only).
  - `applet` (string, required, enum: csv)
  - `csv_parameters` (object, required)
    - `monitored_csv_files` (array of `MonitoredCsvFile`)
    - `mounter_folders` (array of object)
      - `description` (string, default ``)
      - `folder_path` (string, required)
      - `recursive` (boolean, default `false`)
      - `username` (string, required)
  - `device_id` (string, required)
- `MonitoredCsvFile` (object): A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.
  - `exclude` (string, default ``)
  - `files` (string, required): Glob (or comma-separated list) of files to monitor.
  - `folder` (string, required): Must reference one of `mounter_folders[].folder_path`.
  - `tags` (string, default ``)
  - `target_dataset` (string, required)

## The WecCollectedEvent object

Schemas:
- `WecCollectedEvent` (object): One Windows event subscription entry. `event_ids` is required when `event_ids_group` is `Included` or `Excluded`; must be absent when it's `All`.
  - One Windows event subscription entry. `event_ids` is required when `event_ids_group` is `Included` or `Excluded`; must be absent when it's `All`.
  - `event_ids` (array of string): Required when `event_ids_group` is `Included` or `Excluded`; must be omitted (or `null`) when `event_ids_group` is `All`. Entries are strings — individual event IDs (`"4624"`) or ranges (`"4778-4803"`).
  - `event_ids_group` (string, default `All`, enum: All, Included, Excluded)
  - `min_event_level` (string, required, enum: Critical, Error, Warning, Information, Verbose): Minimum event level to collect. `Informational` is accepted as an alias for `Information`.
  - `source` (string, required): Windows event source name (e.g., `Security`, `Application`, `System`).

## The WecConfig object

Schemas:
- `WecCollectedEvent` (object): One Windows event subscription entry. `event_ids` is required when `event_ids_group` is `Included` or `Excluded`; must be absent when it's `All`.
  - One Windows event subscription entry. `event_ids` is required when `event_ids_group` is `Included` or `Excluded`; must be absent when it's `All`.
  - `event_ids` (array of string): Required when `event_ids_group` is `Included` or `Excluded`; must be omitted (or `null`) when `event_ids_group` is `All`. Entries are strings — individual event IDs (`"4624"`) or ranges (`"4778-4803"`).
  - `event_ids_group` (string, default `All`, enum: All, Included, Excluded)
  - `min_event_level` (string, required, enum: Critical, Error, Warning, Information, Verbose): Minimum event level to collect. `Informational` is accepted as an alias for `Information`.
  - `source` (string, required): Windows event source name (e.g., `Security`, `Application`, `System`).
- `WecConfig` (object): Request body for the `wec` (Windows Event Collector) applet — wraps the TLS floor and the non-empty list of collected event subscriptions.
  - Request body for the `wec` (Windows Event Collector) applet — wraps the TLS floor and the non-empty list of collected event subscriptions.
  - `request_data` (object)
    - `collected_events` (array of `WecCollectedEvent`, required, minItems 1)
    - `min_tls_ver` (default `true`): TLS floor. Wire shape is **either** a boolean (`true` = TLS 1.2, `false` = TLS 1.0 — the internal representation) or the spec string `"1.0"` / `"1.2"`. Both forms are accepted on input; the GET response returns the string form.
      - oneOf:
        - (boolean)
        - (string, enum: 1.0, 1.2)
      - (default `true`): TLS floor. Wire shape is **either** a boolean (`true` = TLS 1.2, `false` = TLS 1.0 — the internal representation) or the spec string `"1.0"` / `"1.2"`. Both forms are accepted on input; the GET response returns the string form.

## The WecGetConfigResponse object

Schemas:
- `WecGetConfigResponse` (object): GET-config response for the `wec` applet. The `subscription_manager_url` is `null` until WEC certificate material has been generated on the broker.
  - GET-config response for the `wec` applet. The `subscription_manager_url` is `null` until WEC certificate material has been generated on the broker.
  - `applet` (string, required, enum: wec)
  - `collected_events` (array of object, required)
    - `event_ids` (array of string)
    - `event_ids_group` (string, default `All`)
    - `min_event_level` (string, default `Information`)
    - `source` (string, required)
  - `device_id` (string, required)
  - `min_tls_ver` (string, required, enum: 1.0, 1.2): Response form is always the string `"1.0"` or `"1.2"`.
  - `subscription_manager_url` (string): URL Windows hosts use to subscribe to the broker's WEC collector. Computed from the broker FQDN and CA certificate thumbprint. `null` until WEC certificate material has been generated on the broker.

## The NetflowNetworkSetting object

Schemas:
- `NetflowNetworkSetting` (object): A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - `product` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.
  - `source_network` (string, required): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`).
  - `vendor` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.

## The NetflowDataSource object

Schemas:
- `NetflowDataSource` (object): A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - `UDP_port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `network_settings` (array of `NetflowNetworkSetting`, required, minItems 1): At least one entry; within a single UDP port, `source_network` values must be unique (post-normalization).
- `NetflowNetworkSetting` (object): A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - `product` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.
  - `source_network` (string, required): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`).
  - `vendor` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.

## The NetflowConfig object

Schemas:
- `NetflowConfig` (object): `UDP_port` values must be unique across `netflow_data_sources`.
  - `UDP_port` values must be unique across `netflow_data_sources`.
  - `request_data` (object)
    - `netflow_data_sources` (array of `NetflowDataSource`, required, minItems 1)
- `NetflowDataSource` (object): A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - `UDP_port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `network_settings` (array of `NetflowNetworkSetting`, required, minItems 1): At least one entry; within a single UDP port, `source_network` values must be unique (post-normalization).
- `NetflowNetworkSetting` (object): A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - `product` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.
  - `source_network` (string, required): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`).
  - `vendor` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.

## The NetflowGetConfigResponse object

Schemas:
- `NetflowDataSource` (object): A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.
  - `UDP_port` (string, required, pattern `^[1-9][0-9]{0,4}$`)
  - `network_settings` (array of `NetflowNetworkSetting`, required, minItems 1): At least one entry; within a single UDP port, `source_network` values must be unique (post-normalization).
- `NetflowGetConfigResponse` (object): GET-config response for the `netflow` applet.
  - GET-config response for the `netflow` applet.
  - `applet` (string, required, enum: netflow)
  - `device_id` (string, required)
  - `netflow_data_sources` (array of `NetflowDataSource`, required)
- `NetflowNetworkSetting` (object): A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.
  - `product` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.
  - `source_network` (string, required): IPv4 address, IPv4 CIDR network, or the literal `"Any"` (case-insensitive, normalized to `"Any"`).
  - `vendor` (string, required): ASCII alphanumerics, spaces, hyphens, and underscores.

## The NetworkMapperScanningScheduler object

Schemas:
- `NetworkMapperScanningScheduler` (object): Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - `day_of_week` (string, enum: sun, mon, tue, wed, thu, fri, sat)
  - `method` (string, required, enum: daily, weekly, monthly)
  - `time` (string, required, pattern `^([01]\d|2[0-3]):[0-5]\d$`)
  - `week` (string, enum: 1st, 2nd, 3rd, 4th, last)

## The NetworkMapperParameters object

Schemas:
- `NetworkMapperParameters` (object): Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.
  - Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.
  - `ports` (string, pattern `^\d{1,5}(-\d{1,5})?(,\d{1,5}(-\d{1,5})?)*$`): Comma-separated ports / port-ranges (e.g., `"22,80-81,8000"`). **Required** when `scan_method=TCP_SYN`; **must not** be set when `scan_method=ICMP`.
  - `scan_method` (string, default `ICMP`, enum: ICMP, TCP_SYN)
  - `scan_requests_per_second` (default `1000`)
    - oneOf:
      - (integer, minimum 1, maximum 1000000)
      - (string, pattern `^[1-9][0-9]*$`)
    - (default `1000`)
  - `scanned_ranges` (array of string, items minLength 1): List of IP-range names defined in the platform's IP Ranges. Names are resolved server-side. Must be unique within the list.
  - `scanning_scheduler` (`NetworkMapperScanningScheduler`, required)
- `NetworkMapperScanningScheduler` (object): Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - `day_of_week` (string, enum: sun, mon, tue, wed, thu, fri, sat)
  - `method` (string, required, enum: daily, weekly, monthly)
  - `time` (string, required, pattern `^([01]\d|2[0-3]):[0-5]\d$`)
  - `week` (string, enum: 1st, 2nd, 3rd, 4th, last)

## The NetworkMapperConfig object

Schemas:
- `NetworkMapperConfig` (object): Request body for the `network_mapper` applet — wraps the single scanner configuration block.
  - Request body for the `network_mapper` applet — wraps the single scanner configuration block.
  - `request_data` (object)
    - `network_mapper_parameters` (`NetworkMapperParameters`, required)
- `NetworkMapperParameters` (object): Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.
  - Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.
  - `ports` (string, pattern `^\d{1,5}(-\d{1,5})?(,\d{1,5}(-\d{1,5})?)*$`): Comma-separated ports / port-ranges (e.g., `"22,80-81,8000"`). **Required** when `scan_method=TCP_SYN`; **must not** be set when `scan_method=ICMP`.
  - `scan_method` (string, default `ICMP`, enum: ICMP, TCP_SYN)
  - `scan_requests_per_second` (default `1000`)
    - oneOf:
      - (integer, minimum 1, maximum 1000000)
      - (string, pattern `^[1-9][0-9]*$`)
    - (default `1000`)
  - `scanned_ranges` (array of string, items minLength 1): List of IP-range names defined in the platform's IP Ranges. Names are resolved server-side. Must be unique within the list.
  - `scanning_scheduler` (`NetworkMapperScanningScheduler`, required)
- `NetworkMapperScanningScheduler` (object): Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - Scanning scheduler — three discriminated cases driven by `method`. `daily` permits only `time`; `weekly` requires `day_of_week`; `monthly` requires both `day_of_week` and `week`.
  - `day_of_week` (string, enum: sun, mon, tue, wed, thu, fri, sat)
  - `method` (string, required, enum: daily, weekly, monthly)
  - `time` (string, required, pattern `^([01]\d|2[0-3]):[0-5]\d$`)
  - `week` (string, enum: 1st, 2nd, 3rd, 4th, last)

## The NetworkMapperGetConfigResponse object

Schemas:
- `NetworkMapperGetConfigResponse` (object): GET-config response for the `network_mapper` applet. The scheduler `method` is rendered in the user-friendly form (`Run daily` / `Run weekly` / `Run monthly`).
  - GET-config response for the `network_mapper` applet. The scheduler `method` is rendered in the user-friendly form (`Run daily` / `Run weekly` / `Run monthly`).
  - `applet` (string, required, enum: network_mapper)
  - `device_id` (string, required)
  - `network_mapper_parameters` (object, required)
    - `ports` (string)
    - `scan_method` (string, required, enum: ICMP, TCP_SYN)
    - `scan_requests_per_second` (integer, required)
    - `scanned_ranges` (array of string)
    - `scanning_scheduler` (object, required)
      - `day_of_week` (string, enum: sun, mon, tue, wed, thu, fri, sat)
      - `method` (string, required, enum: Run daily, Run weekly, Run monthly)
      - `time` (string, required)
      - `week` (string, enum: 1st, 2nd, 3rd, 4th, last)

## The LocalAgentProxy object

Schemas:
- `LocalAgentProxy` (object): Local-agent proxy sub-configuration. When `enabled=true`, `port` is required. When `enabled=false`, `port` and `listening_interface` must be omitted (or left as defaults).
  - Local-agent proxy sub-configuration. When `enabled=true`, `port` is required. When `enabled=false`, `port` and `listening_interface` must be omitted (or left as defaults).
  - `enabled` (boolean, required)
  - `listening_interface` (string, default `all`): `"all"`, a valid IPv4/IPv6 address, or an interface name (letters, digits, `.`, `:`, `_`, `-`; up to 64 chars).
  - `port` (string, default ``): Numeric string in `[1, 65535]`. Empty when proxy disabled.

## The LocalAgentSettingsConfig object

Schemas:
- `LocalAgentProxy` (object): Local-agent proxy sub-configuration. When `enabled=true`, `port` is required. When `enabled=false`, `port` and `listening_interface` must be omitted (or left as defaults).
  - Local-agent proxy sub-configuration. When `enabled=true`, `port` is required. When `enabled=false`, `port` and `listening_interface` must be omitted (or left as defaults).
  - `enabled` (boolean, required)
  - `listening_interface` (string, default `all`): `"all"`, a valid IPv4/IPv6 address, or an interface name (letters, digits, `.`, `:`, `_`, `-`; up to 64 chars).
  - `port` (string, default ``): Numeric string in `[1, 65535]`. Empty when proxy disabled.
- `LocalAgentSettingsConfig` (object): At least one of `proxy.enabled` or `caching` must be `true`, otherwise the activation request is rejected.
  - At least one of `proxy.enabled` or `caching` must be `true`, otherwise the activation request is rejected.
  - `request_data` (object)
    - `caching` (boolean, default `false`)
    - `proxy` (`LocalAgentProxy`)

## The LocalAgentSettingsGetConfigResponse object

Schemas:
- `LocalAgentSettingsGetConfigResponse` (object): GET-config response for the `local_agent_settings` applet.
  - GET-config response for the `local_agent_settings` applet.
  - `applet` (string, required, enum: local_agent_settings)
  - `caching` (boolean, required, default `false`)
  - `device_id` (string, required)
  - `proxy` (object, required)
    - `enabled` (boolean, required)
    - `listening_interface` (string, default `all`)
    - `port` (string, required)
