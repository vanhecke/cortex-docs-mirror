# Models

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 2 of 8

## The PapiErrorResponse object

```yaml
components:
  schemas:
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
```

## The PapiFieldError object

```yaml
components:
  schemas:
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
```

## The BrokerActionStatus object

```yaml
components:
  schemas:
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

## The LifecycleActionResponse object

```yaml
components:
  schemas:
    LifecycleActionResponse:
      type: object
      description: Acknowledgement of an accepted lifecycle action (reboot, shutdown, or upgrade).
      required:
      - action_id
      properties:
        action_id:
          type: string
          description: |
            Opaque identifier of the asynchronous lifecycle action; poll
            [`getActionStatus`](#operation/getActionStatus).
```

## The ImageType object

```yaml
components:
  schemas:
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

## The GetBrokersRequestParams object

```yaml
components:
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
```

## The GetBrokersFilters object

```yaml
components:
  schemas:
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
```

## The EditBrokerRequestParams object

```yaml
components:
  schemas:
    EditBrokerRequestParams:
      type: object
      description: |
        Request body for [`editBroker`](#operation/editBroker). The patch
        fields are nested inside `request_data`.
      additionalProperties: false
      required:
      - request_data
      properties:
        request_data:
          "$ref": "#/components/schemas/EditBrokerFields"
    EditBrokerFields:
      type: object
      description: |
        Patch for a single broker. Any field omitted from the body is left
        unchanged. Server-side validation rules are described per-field
        below.
      additionalProperties: false
      properties:
        name:
          type: string
          description: New display name for the broker.
        fqdn:
          type: string
          description: New fully qualified domain name.
        proxy:
          "$ref": "#/components/schemas/ProxyConfig"
        webui_port:
          type: string
          description: |
            Port the broker's web UI listens on. Must parse as an integer
            in `[1, 65535]`.
        ntp:
          type: array
          description: List of NTP server hostnames or IPs.
          items:
            type: string
            minLength: 1
        internal_network:
          type: string
          description: 'Internal network CIDR. Must parse as an IPv4 network.

            '
        auto_upgrade:
          type: boolean
          description: |
            Master switch for auto-upgrade. When `true`, `upgrade_window`
            should also be provided.
        upgrade_window:
          "$ref": "#/components/schemas/UpgradeWindow"
        allow_monitoring:
          type: boolean
          description: Whether the broker reports monitoring metrics.
        ssh_enabled:
          type: boolean
          description: Whether SSH access to the broker is enabled.
        ssh_keys:
          type: array
          description: |
            Authorized SSH public keys. Each entry must start with one of
            `ssh-rsa`, `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-`.
          items:
            type: string
            minLength: 1
        welcome_message:
          type: string
          description: SSH login banner.
        ssl_crt:
          type: string
          description: PEM-encoded server certificate (paired with `ssl_key`).
        ssl_key:
          type: string
          description: PEM-encoded private key (paired with `ssl_crt`).
        ssl_crt_file_name:
          type: string
          description: Display name for the SSL certificate file.
        ssl_key_file_name:
          type: string
          description: Display name for the SSL key file.
        custom_ca:
          "$ref": "#/components/schemas/CustomCACertificate"
        broker_ui_password:
          type: string
          description: |
            New broker web-UI admin password (write-only; never returned
            by `getBrokers`).
          format: password
    ProxyConfig:
      type: object
      additionalProperties: false
      description: Broker outbound proxy configuration.
      properties:
        type:
          type: string
          enum:
          - none
          - http
          - socks4
          - socks5
          default: none
          description: Proxy protocol (lowercase).
        host:
          type: string
          description: Proxy host. Empty string disables.
        port:
          type: string
          description: Proxy port (string form, integer in `[1, 65535]`).
        user:
          type: string
          description: Proxy username.
        pass:
          type: string
          format: password
          description: Proxy password (write-only).
    UpgradeWindow:
      type: object
      additionalProperties: false
      description: |
        Recurring maintenance window for auto-upgrade. Must be at least
        4 hours long when both `start_time` and `end_time` are provided.
      properties:
        days:
          type: array
          description: |
            Days of the week the window applies. Accepts ISO weekday
            integers (1=Monday … 7=Sunday) or English day names
            ("Monday", "Tuesday", …).
          items:
            oneOf:
            - type: integer
              minimum: 1
              maximum: 7
            - type: string
              enum:
              - Monday
              - Tuesday
              - Wednesday
              - Thursday
              - Friday
              - Saturday
              - Sunday
        start_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        end_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        timezone:
          type: string
          description: IANA timezone identifier (e.g., `UTC`, `Europe/Berlin`).
        schedule:
          type: string
          enum:
          - any
          - specific
          description: |
            `any` = window applies any time of day on `days`; `specific`
            = window bounded by `start_time`/`end_time`.
    CustomCACertificate:
      type: object
      additionalProperties: false
      description: Custom trusted-CA certificate to install on the broker.
      properties:
        cert:
          type: string
          description: PEM-encoded CA certificate chain.
        name:
          type: string
          description: Display name for the certificate.
        details:
          type: string
          description: Free-form description.
```

## The EditBrokerFields object

```yaml
components:
  schemas:
    EditBrokerFields:
      type: object
      description: |
        Patch for a single broker. Any field omitted from the body is left
        unchanged. Server-side validation rules are described per-field
        below.
      additionalProperties: false
      properties:
        name:
          type: string
          description: New display name for the broker.
        fqdn:
          type: string
          description: New fully qualified domain name.
        proxy:
          "$ref": "#/components/schemas/ProxyConfig"
        webui_port:
          type: string
          description: |
            Port the broker's web UI listens on. Must parse as an integer
            in `[1, 65535]`.
        ntp:
          type: array
          description: List of NTP server hostnames or IPs.
          items:
            type: string
            minLength: 1
        internal_network:
          type: string
          description: 'Internal network CIDR. Must parse as an IPv4 network.

            '
        auto_upgrade:
          type: boolean
          description: |
            Master switch for auto-upgrade. When `true`, `upgrade_window`
            should also be provided.
        upgrade_window:
          "$ref": "#/components/schemas/UpgradeWindow"
        allow_monitoring:
          type: boolean
          description: Whether the broker reports monitoring metrics.
        ssh_enabled:
          type: boolean
          description: Whether SSH access to the broker is enabled.
        ssh_keys:
          type: array
          description: |
            Authorized SSH public keys. Each entry must start with one of
            `ssh-rsa`, `ssh-ed25519`, `ssh-dss`, `ecdsa-sha2-`.
          items:
            type: string
            minLength: 1
        welcome_message:
          type: string
          description: SSH login banner.
        ssl_crt:
          type: string
          description: PEM-encoded server certificate (paired with `ssl_key`).
        ssl_key:
          type: string
          description: PEM-encoded private key (paired with `ssl_crt`).
        ssl_crt_file_name:
          type: string
          description: Display name for the SSL certificate file.
        ssl_key_file_name:
          type: string
          description: Display name for the SSL key file.
        custom_ca:
          "$ref": "#/components/schemas/CustomCACertificate"
        broker_ui_password:
          type: string
          description: |
            New broker web-UI admin password (write-only; never returned
            by `getBrokers`).
          format: password
    ProxyConfig:
      type: object
      additionalProperties: false
      description: Broker outbound proxy configuration.
      properties:
        type:
          type: string
          enum:
          - none
          - http
          - socks4
          - socks5
          default: none
          description: Proxy protocol (lowercase).
        host:
          type: string
          description: Proxy host. Empty string disables.
        port:
          type: string
          description: Proxy port (string form, integer in `[1, 65535]`).
        user:
          type: string
          description: Proxy username.
        pass:
          type: string
          format: password
          description: Proxy password (write-only).
    UpgradeWindow:
      type: object
      additionalProperties: false
      description: |
        Recurring maintenance window for auto-upgrade. Must be at least
        4 hours long when both `start_time` and `end_time` are provided.
      properties:
        days:
          type: array
          description: |
            Days of the week the window applies. Accepts ISO weekday
            integers (1=Monday … 7=Sunday) or English day names
            ("Monday", "Tuesday", …).
          items:
            oneOf:
            - type: integer
              minimum: 1
              maximum: 7
            - type: string
              enum:
              - Monday
              - Tuesday
              - Wednesday
              - Thursday
              - Friday
              - Saturday
              - Sunday
        start_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        end_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        timezone:
          type: string
          description: IANA timezone identifier (e.g., `UTC`, `Europe/Berlin`).
        schedule:
          type: string
          enum:
          - any
          - specific
          description: |
            `any` = window applies any time of day on `days`; `specific`
            = window bounded by `start_time`/`end_time`.
    CustomCACertificate:
      type: object
      additionalProperties: false
      description: Custom trusted-CA certificate to install on the broker.
      properties:
        cert:
          type: string
          description: PEM-encoded CA certificate chain.
        name:
          type: string
          description: Display name for the certificate.
        details:
          type: string
          description: Free-form description.
```

## The ProxyConfig object

```yaml
components:
  schemas:
    ProxyConfig:
      type: object
      additionalProperties: false
      description: Broker outbound proxy configuration.
      properties:
        type:
          type: string
          enum:
          - none
          - http
          - socks4
          - socks5
          default: none
          description: Proxy protocol (lowercase).
        host:
          type: string
          description: Proxy host. Empty string disables.
        port:
          type: string
          description: Proxy port (string form, integer in `[1, 65535]`).
        user:
          type: string
          description: Proxy username.
        pass:
          type: string
          format: password
          description: Proxy password (write-only).
```

## The UpgradeWindow object

```yaml
components:
  schemas:
    UpgradeWindow:
      type: object
      additionalProperties: false
      description: |
        Recurring maintenance window for auto-upgrade. Must be at least
        4 hours long when both `start_time` and `end_time` are provided.
      properties:
        days:
          type: array
          description: |
            Days of the week the window applies. Accepts ISO weekday
            integers (1=Monday … 7=Sunday) or English day names
            ("Monday", "Tuesday", …).
          items:
            oneOf:
            - type: integer
              minimum: 1
              maximum: 7
            - type: string
              enum:
              - Monday
              - Tuesday
              - Wednesday
              - Thursday
              - Friday
              - Saturday
              - Sunday
        start_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        end_time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
          description: "`HH:MM` in 24-hour format."
        timezone:
          type: string
          description: IANA timezone identifier (e.g., `UTC`, `Europe/Berlin`).
        schedule:
          type: string
          enum:
          - any
          - specific
          description: |
            `any` = window applies any time of day on `days`; `specific`
            = window bounded by `start_time`/`end_time`.
```

## The CustomCACertificate object

```yaml
components:
  schemas:
    CustomCACertificate:
      type: object
      additionalProperties: false
      description: Custom trusted-CA certificate to install on the broker.
      properties:
        cert:
          type: string
          description: PEM-encoded CA certificate chain.
        name:
          type: string
          description: Display name for the certificate.
        details:
          type: string
          description: Free-form description.
```

## The EditBrokerResponse object

```yaml
components:
  schemas:
    EditBrokerResponse:
      type: object
      description: Acknowledgement of an accepted edit.
      required:
      - action_id
      properties:
        action_id:
          type: string
          description: |
            Opaque identifier (UUID) of the asynchronous action; poll
            [`getActionStatus`](#operation/getActionStatus).
```

