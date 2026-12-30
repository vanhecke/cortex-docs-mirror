# Brokers

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Brokers
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/brokers
Part: 2 of 5
## List registered Broker VMs

> Return all brokers registered with the tenant, optionally filtered\
> by one or more `device_id` and/or `device_name` values supplied in\
> the request body.\
> \
> The response is a JSON array of broker records, each carrying the\
> broker identity (device_id, name, FQDN, version), connectivity and\
> configuration status, resource usage (CPU, memory, disk), network\
> configuration (interfaces, subnet, proxy, NTP), policy\
> (auto-upgrade window, SSH access, SSL/CA certificates), and the\
> list of currently configured applets with their per-applet status\
> and metrics.\
> \
> **No pagination today** — the full list is returned in a single\
> response. Filters are applied server-side: `device_id` by exact\
> match, and `device_name` by shell-style wildcard (`fnmatch`,\
> case-insensitive when a `*`/`?` wildcard is present) falling back\
> to exact match for values without wildcards.\
> \
> **Filtered no-match returns `null`** — when a filter is supplied\
> but no broker matches, the `200` body is JSON `null` (not `[]`).\
> An unfiltered request always returns a JSON array.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  schemas:
    GetBrokersRequestParams:
      type: object
      description: |
        Optional filters for [`getBrokers`](#operation/getBrokers). Omit
        the body (or send `{}`) to return every broker. Filters are
        nested inside `request_data`.
      additionalProperties: false
      properties:
        request_data:
          "$ref": "#/components/schemas/GetBrokersFilters"
    GetBrokersFilters:
      type: object
      description: |
        Filter fields carried inside `request_data` of
        `GetBrokersRequestParams`.
      additionalProperties: false
      properties:
        id:
          type: array
          description: Exact-match filter on `device_id`.
          items:
            type: string
            minLength: 1
        name:
          type: array
          description: |
            Filter on `device_name`. A value containing shell-style
            wildcards (`*`, `?`) is matched with `fnmatch`
            (case-insensitive); a value without wildcards is matched
            exactly (case-sensitive). Multiple values are OR-combined.
          items:
            type: string
            minLength: 1
    BrokerDeviceInfo:
      type: object
      description: Full inventory record for a single registered broker.
      required:
      - device_id
      - device_name
      - status
      - version
      - external_interface
      - all_interfaces
      - configuration_status
      - fqdn
      - ntp_servers
      - internal_network_subnet
      - monitoring
      - apps
      properties:
        device_id:
          type: string
          description: Unique identifier of the broker within the tenant.
        device_name:
          type: string
          description: Operator-supplied display name.
        status:
          type: string
          description: |
            Connectivity / lifecycle status of the broker (e.g.,
            `CONNECTED`, `DISCONNECTED`, transitory states such as
            `IMPORT_CONFIG`).
        version:
          type: string
          description: Broker VM platform version (e.g., `10.2.0`).
        os_updates_status:
          type: string
          nullable: true
          description: |
            OS-updates state derived by the tenant: `up_to_date` or
            `updates_available`. `null` for older brokers that don't report
            an OS-updates version.
        os_updates_version:
          type: string
          nullable: true
          description: |
            OS-updates version currently applied on the broker: a 12-character
            hex fingerprint (truncated SHA-256 of the apt repository's
            `InRelease` file). `null` for older brokers that don't report the
            field.
        latest_os_updates_version:
          type: string
          nullable: true
          description: |
            Most recent OS-updates version the broker sees on its configured
            apt repository, in the same 12-character hex format as
            `os_updates_version`. When the two differ, an OS update is
            available and can be applied with
            [`osUpdateBroker`](#operation/osUpdateBroker). `null` for older
            brokers that don't report the field, or when the reported value
            isn't a valid 12-character hex string.
        external_interface:
          type: string
          description: IP address of the broker's externally-facing interface.
        all_interfaces:
          type: array
          description: IP addresses of every configured interface.
          items:
            type: string
        cluster_name:
          type: string
          nullable: true
          description: Cluster the broker belongs to, or `null` if standalone.
        configuration_status:
          type: string
          description: |
            Whether the broker's persisted configuration matches its
            applied configuration (e.g., `UP_TO_DATE`, `Configured`,
            `Misconfigured`).
        cpu_usage:
          type: number
          format: float
          nullable: true
          description: Recent CPU usage as a percentage (0–100), or `null` if unavailable.
        memory_usage:
          type: number
          format: float
          nullable: true
          description: Recent memory usage as a percentage (0–100), or `null` if unavailable.
        disk_usage:
          type: number
          format: float
          nullable: true
          description: Recent disk usage as a percentage (0–100), or `null` if unavailable.
        last_seen:
          type: string
          nullable: true
          description: ISO 8601 UTC timestamp of the broker's last sync.
        upgrade_time:
          type: string
          nullable: true
          description: ISO 8601 UTC timestamp of the broker's last upgrade.
        fqdn:
          type: string
          description: Broker's fully qualified domain name.
        proxy_server:
          "$ref": "#/components/schemas/ProxyServer"
        web_ui_listening_port:
          type: string
          nullable: true
          description: Port the broker web UI listens on, or `null`.
        ntp_servers:
          type: array
          description: Configured NTP servers.
          items:
            type: string
        internal_network_subnet:
          type: string
          description: Broker internal subnet CIDR.
        auto_upgrade:
          "$ref": "#/components/schemas/AutoUpgrade"
        monitoring:
          type: boolean
          description: Whether monitoring metric collection is enabled.
        ssh_access:
          "$ref": "#/components/schemas/SSHAccess"
        ssl_server_certificates:
          "$ref": "#/components/schemas/SSLServerCertificates"
        trusted_ca_certificate:
          "$ref": "#/components/schemas/TrustedCACertificate"
        apps:
          type: array
          description: |
            Currently configured applets and their per-applet status +
            metrics. Inactive applets are omitted.
          items:
            "$ref": "#/components/schemas/BrokerApp"
    ProxyServer:
      type: object
      nullable: true
      description: |
        Outbound proxy currently configured on the broker, or `null` when
        no proxy is set (`type` was `none`/`disabled`/empty).
      required:
      - type
      properties:
        type:
          type: string
          description: Proxy protocol.
          enum:
          - http
          - socks4
          - socks5
        address:
          type: string
          nullable: true
        port:
          type: string
          nullable: true
        username:
          type: string
          nullable: true
    AutoUpgrade:
      type: object
      description: Auto-upgrade policy as returned by `getBrokers`.
      required:
      - enabled
      properties:
        enabled:
          type: boolean
        days_in_week:
          type: array
          nullable: true
          description: |
            Day names the window applies, when `enabled` and a specific
            window is configured.
          items:
            type: string
            enum:
            - Monday
            - Tuesday
            - Wednesday
            - Thursday
            - Friday
            - Saturday
            - Sunday
        schedule:
          type: string
          nullable: true
          enum:
          - any
          - specific
        schedule_from:
          type: string
          nullable: true
          description: "`HH:MM` start of window."
        schedule_to:
          type: string
          nullable: true
          description: "`HH:MM` end of window."
        timezone:
          type: string
          nullable: true
    SSHAccess:
      type: object
      description: SSH access policy as returned by `getBrokers`.
      required:
      - type
      properties:
        type:
          type: string
          enum:
          - enabled
          - disabled
        welcome_message:
          type: string
          nullable: true
        ssh_public_keys:
          type: array
          nullable: true
          items:
            type: string
    SSLServerCertificates:
      description: 'Currently-installed SSL serving certificate, as returned by `getBrokers`. Both `server_certificate` and `private_key` are display-name references; raw PEM material is never returned.

        '
      type: object
      nullable: true
      required:
      - server_certificate
      - private_key
      properties:
        server_certificate:
          "$ref": "#/components/schemas/ServerCertificate"
        private_key:
          type: string
          description: Display name of the private-key file.
    ServerCertificate:
      description: 'Display-name reference to an installed SSL server certificate, including its `expires_on` ISO timestamp.

        '
      type: object
      required:
      - name
      - expires_on
      properties:
        name:
          type: string
        expires_on:
          type: string
          description: ISO 8601 UTC timestamp of certificate expiration.
    TrustedCACertificate:
      description: 'Custom trusted CA certificate currently installed on the broker, as returned by `getBrokers`.

        '
      type: object
      nullable: true
      required:
      - name
      - expires_on
      properties:
        name:
          type: string
        expires_on:
          type: string
          description: ISO 8601 UTC timestamp of CA certificate expiration.
    BrokerApp:
      type: object
      description: |
        Per-applet entry within a broker's `apps` list.
        `name` is the applet display name (e.g., `WEC`, `CSV`,
        `Network Mapper`); `status` reflects the applet runtime state.

        **Note:** additional metric fields are injected dynamically by the
        backend from each applet's own metrics class. They are not
        enumerated here because the set is open-ended per applet. Treat
        unknown fields as informational.
      required:
      - name
      - status
      properties:
        name:
          type: string
        status:
          type: string
          description: |
            Applet runtime status. Known values: `Connected`,
            `WARNING`, `ERROR`, `activating`, `deactivating`,
            `updating`.
        errors:
          type: array
          description: |
            Present when `status` is `WARNING` or `ERROR` and the applet
            surfaced one or more reason entries.
          items:
            "$ref": "#/components/schemas/AppError"
      additionalProperties: true
    AppError:
      description: 'Per-applet error or warning entry surfaced under `BrokerApp.errors`.

        '
      type: object
      required:
      - classification
      - timestamp
      - message
      properties:
        classification:
          type: string
          enum:
          - Error
          - Warning
        timestamp:
          type: string
          description: ISO 8601 UTC timestamp.
        message:
          type: string
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
  responses:
    BadRequest:
      description: |
        Request validation failed. `errors` is present when the failure
        originates from Pydantic schema validation; otherwise only
        `description` is populated.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/":
    get:
      tags:
      - brokers
      operationId: getBrokers
      summary: List registered Broker VMs
      description: |
        Return all brokers registered with the tenant, optionally filtered
        by one or more `device_id` and/or `device_name` values supplied in
        the request body.

        The response is a JSON array of broker records, each carrying the
        broker identity (device_id, name, FQDN, version), connectivity and
        configuration status, resource usage (CPU, memory, disk), network
        configuration (interfaces, subnet, proxy, NTP), policy
        (auto-upgrade window, SSH access, SSL/CA certificates), and the
        list of currently configured applets with their per-applet status
        and metrics.

        **No pagination today** — the full list is returned in a single
        response. Filters are applied server-side: `device_id` by exact
        match, and `device_name` by shell-style wildcard (`fnmatch`,
        case-insensitive when a `*`/`?` wildcard is present) falling back
        to exact match for values without wildcards.

        **Filtered no-match returns `null`** — when a filter is supplied
        but no broker matches, the `200` body is JSON `null` (not `[]`).
        An unfiltered request always returns a JSON array.

        **Required permission:** Data Broker > Broker Service > View/Edit.
      requestBody:
        required: false
        description: Optional filters.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetBrokersRequestParams"
      responses:
        '200':
          description: |
            Brokers matching the request. An unfiltered request returns a
            JSON array (possibly empty). A filtered request that matches
            nothing returns JSON `null` — hence the schema is nullable.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    type: array
                    nullable: true
                    items:
                      "$ref": "#/components/schemas/BrokerDeviceInfo"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

