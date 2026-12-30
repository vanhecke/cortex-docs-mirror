# Models

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/models
Part: 3 of 8
## The GenerateTokenResponse object

```yaml
components:
  schemas:
    GenerateTokenResponse:
      description: 'Payload returned by `generateRegistrationToken`. The `token` is opaque to the caller; pass it verbatim to the broker''s direct API `/public_api/v1/register` endpoint.

        '
      type: object
      required:
      - token
      properties:
        token:
          type: string
          minLength: 1
          description: |
            Opaque registration token. Pass verbatim to the appliance's
            direct API `/public_api/v1/register` endpoint.
```

## The BrokerDeviceInfo object

```yaml
components:
  schemas:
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
```

## The ProxyServer object

```yaml
components:
  schemas:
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
```

## The AutoUpgrade object

```yaml
components:
  schemas:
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
```

## The SSHAccess object

```yaml
components:
  schemas:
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
```

## The ServerCertificate object

```yaml
components:
  schemas:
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
```

## The SSLServerCertificates object

```yaml
components:
  schemas:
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
```

## The TrustedCACertificate object

```yaml
components:
  schemas:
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
```

## The AppError object

```yaml
components:
  schemas:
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
```

## The BrokerApp object

```yaml
components:
  schemas:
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
```

## The ActionStatusResponse object

```yaml
components:
  schemas:
    ActionStatusResponse:
      description: 'Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.

        '
      type: object
      required:
      - status
      properties:
        status:
          "$ref": "#/components/schemas/BrokerActionStatus"
    BrokerActionStatus:
      type: string
      description: Possible states of an asynchronous broker action.
      enum:
      - SUBMITTED
      - IN_PROGRESS
      - COMPLETED
      - UP_TO_DATE
      - FAILED
      - NOT_AVAILABLE
```

## The DownloadImageRequest object

```yaml
components:
  schemas:
    DownloadImageRequest:
      description: 'Body for `downloadInstallImage`. The `type` selector, nested inside `request_data`, picks the hypervisor image format.

        '
      type: object
      required:
      - request_data
      additionalProperties: false
      properties:
        request_data:
          type: object
          required:
          - type
          additionalProperties: false
          properties:
            type:
              "$ref": "#/components/schemas/ImageType"
    ImageType:
      type: string
      description: Hypervisor format of a Broker VM install image.
      enum:
      - OVA
      - QCOW2
      - VHD
      - VHD_AZURE
      - VMDK
```

## The ImageDownloadInfo object

```yaml
components:
  schemas:
    ImageDownloadInfo:
      description: 'Payload returned by `downloadInstallImage`. The `download_url` is a short-lived signed URL for direct image download.

        '
      type: object
      required:
      - image_type
      - download_url
      - file_name
      properties:
        image_type:
          "$ref": "#/components/schemas/ImageType"
        download_url:
          type: string
          format: uri
          description: Short-lived signed URL for direct image download.
        file_name:
          type: string
          description: Suggested filename for the download.
        version:
          type: string
          nullable: true
          description: Broker VM platform version embedded in the image.
    ImageType:
      type: string
      description: Hypervisor format of a Broker VM install image.
      enum:
      - OVA
      - QCOW2
      - VHD
      - VHD_AZURE
      - VMDK
```

