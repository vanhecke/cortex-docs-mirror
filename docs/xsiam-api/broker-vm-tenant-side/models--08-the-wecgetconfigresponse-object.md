# Models

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 8 of 8

## The WecGetConfigResponse object

```yaml
components:
  schemas:
    WecGetConfigResponse:
      description: 'GET-config response for the `wec` applet. The `subscription_manager_url` is `null` until WEC certificate material has been generated on the broker.

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - min_tls_ver
      - collected_events
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - wec
        subscription_manager_url:
          type: string
          nullable: true
          description: |
            URL Windows hosts use to subscribe to the broker's WEC
            collector. Computed from the broker FQDN and CA certificate
            thumbprint. `null` until WEC certificate material has been
            generated on the broker.
        min_tls_ver:
          type: string
          enum:
          - '1.0'
          - '1.2'
          description: Response form is always the string `"1.0"` or `"1.2"`.
        collected_events:
          type: array
          items:
            type: object
            additionalProperties: false
            required:
            - source
            properties:
              source:
                type: string
              min_event_level:
                type: string
                default: Information
              event_ids_group:
                type: string
                default: All
              event_ids:
                type: array
                nullable: true
                items:
                  type: string
```

## The NetflowNetworkSetting object

```yaml
components:
  schemas:
    NetflowNetworkSetting:
      description: 'A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.

        '
      type: object
      additionalProperties: false
      required:
      - source_network
      - vendor
      - product
      properties:
        source_network:
          type: string
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`).
        vendor:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
        product:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
```

## The NetflowDataSource object

```yaml
components:
  schemas:
    NetflowDataSource:
      description: 'A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.

        '
      type: object
      additionalProperties: false
      required:
      - UDP_port
      - network_settings
      properties:
        UDP_port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
        network_settings:
          type: array
          minItems: 1
          description: |
            At least one entry; within a single UDP port,
            `source_network` values must be unique
            (post-normalization).
          items:
            "$ref": "#/components/schemas/NetflowNetworkSetting"
    NetflowNetworkSetting:
      description: 'A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.

        '
      type: object
      additionalProperties: false
      required:
      - source_network
      - vendor
      - product
      properties:
        source_network:
          type: string
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`).
        vendor:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
        product:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
```

## The NetflowConfig object

```yaml
components:
  schemas:
    NetflowConfig:
      type: object
      additionalProperties: false
      required:
      - netflow_data_sources
      description: "`UDP_port` values must be unique across `netflow_data_sources`.\n"
      properties:
        request_data:
          type: object
          required:
          - netflow_data_sources
          properties:
            netflow_data_sources:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/NetflowDataSource"
    NetflowDataSource:
      description: 'A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.

        '
      type: object
      additionalProperties: false
      required:
      - UDP_port
      - network_settings
      properties:
        UDP_port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
        network_settings:
          type: array
          minItems: 1
          description: |
            At least one entry; within a single UDP port,
            `source_network` values must be unique
            (post-normalization).
          items:
            "$ref": "#/components/schemas/NetflowNetworkSetting"
    NetflowNetworkSetting:
      description: 'A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.

        '
      type: object
      additionalProperties: false
      required:
      - source_network
      - vendor
      - product
      properties:
        source_network:
          type: string
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`).
        vendor:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
        product:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
```

## The NetflowGetConfigResponse object

```yaml
components:
  schemas:
    NetflowGetConfigResponse:
      description: 'GET-config response for the `netflow` applet.

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - netflow_data_sources
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - netflow
        netflow_data_sources:
          type: array
          items:
            "$ref": "#/components/schemas/NetflowDataSource"
    NetflowDataSource:
      description: 'A Netflow data source grouped by UDP port. Within a single port, every `source_network` must be unique.

        '
      type: object
      additionalProperties: false
      required:
      - UDP_port
      - network_settings
      properties:
        UDP_port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
        network_settings:
          type: array
          minItems: 1
          description: |
            At least one entry; within a single UDP port,
            `source_network` values must be unique
            (post-normalization).
          items:
            "$ref": "#/components/schemas/NetflowNetworkSetting"
    NetflowNetworkSetting:
      description: 'A single network-setting entry within a Netflow data source — maps a `source_network` to a vendor/product pair.

        '
      type: object
      additionalProperties: false
      required:
      - source_network
      - vendor
      - product
      properties:
        source_network:
          type: string
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`).
        vendor:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
        product:
          type: string
          description: 'ASCII alphanumerics, spaces, hyphens, and underscores.

            '
```

## The NetworkMapperScanningScheduler object

```yaml
components:
  schemas:
    NetworkMapperScanningScheduler:
      type: object
      additionalProperties: false
      required:
      - method
      - time
      description: |
        Scanning scheduler — three discriminated cases driven by
        `method`. `daily` permits only `time`; `weekly` requires
        `day_of_week`; `monthly` requires both `day_of_week` and `week`.
      properties:
        method:
          type: string
          enum:
          - daily
          - weekly
          - monthly
        time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
        day_of_week:
          type: string
          enum:
          - sun
          - mon
          - tue
          - wed
          - thu
          - fri
          - sat
          nullable: true
        week:
          type: string
          enum:
          - 1st
          - 2nd
          - 3rd
          - 4th
          - last
          nullable: true
```

## The NetworkMapperParameters object

```yaml
components:
  schemas:
    NetworkMapperParameters:
      description: 'Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.

        '
      type: object
      additionalProperties: false
      required:
      - scanning_scheduler
      properties:
        scan_method:
          type: string
          enum:
          - ICMP
          - TCP_SYN
          default: ICMP
        scan_requests_per_second:
          oneOf:
          - type: integer
            minimum: 1
            maximum: 1000000
          - type: string
            pattern: "^[1-9][0-9]*$"
          default: 1000
        scanning_scheduler:
          "$ref": "#/components/schemas/NetworkMapperScanningScheduler"
        scanned_ranges:
          type: array
          description: |
            List of IP-range names defined in the platform's IP Ranges.
            Names are resolved server-side. Must be unique within the list.
          items:
            type: string
            minLength: 1
        ports:
          type: string
          nullable: true
          pattern: "^\\d{1,5}(-\\d{1,5})?(,\\d{1,5}(-\\d{1,5})?)*$"
          description: |
            Comma-separated ports / port-ranges (e.g., `"22,80-81,8000"`).
            **Required** when `scan_method=TCP_SYN`; **must not** be set
            when `scan_method=ICMP`.
    NetworkMapperScanningScheduler:
      type: object
      additionalProperties: false
      required:
      - method
      - time
      description: |
        Scanning scheduler — three discriminated cases driven by
        `method`. `daily` permits only `time`; `weekly` requires
        `day_of_week`; `monthly` requires both `day_of_week` and `week`.
      properties:
        method:
          type: string
          enum:
          - daily
          - weekly
          - monthly
        time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
        day_of_week:
          type: string
          enum:
          - sun
          - mon
          - tue
          - wed
          - thu
          - fri
          - sat
          nullable: true
        week:
          type: string
          enum:
          - 1st
          - 2nd
          - 3rd
          - 4th
          - last
          nullable: true
```

## The NetworkMapperConfig object

```yaml
components:
  schemas:
    NetworkMapperConfig:
      description: 'Request body for the `network_mapper` applet — wraps the single scanner configuration block.

        '
      type: object
      additionalProperties: false
      required:
      - network_mapper_parameters
      properties:
        request_data:
          type: object
          required:
          - network_mapper_parameters
          properties:
            network_mapper_parameters:
              "$ref": "#/components/schemas/NetworkMapperParameters"
    NetworkMapperParameters:
      description: 'Single-scanner configuration for the `network_mapper` applet. `TCP_SYN` requires `ports`; `ICMP` rejects `ports`.

        '
      type: object
      additionalProperties: false
      required:
      - scanning_scheduler
      properties:
        scan_method:
          type: string
          enum:
          - ICMP
          - TCP_SYN
          default: ICMP
        scan_requests_per_second:
          oneOf:
          - type: integer
            minimum: 1
            maximum: 1000000
          - type: string
            pattern: "^[1-9][0-9]*$"
          default: 1000
        scanning_scheduler:
          "$ref": "#/components/schemas/NetworkMapperScanningScheduler"
        scanned_ranges:
          type: array
          description: |
            List of IP-range names defined in the platform's IP Ranges.
            Names are resolved server-side. Must be unique within the list.
          items:
            type: string
            minLength: 1
        ports:
          type: string
          nullable: true
          pattern: "^\\d{1,5}(-\\d{1,5})?(,\\d{1,5}(-\\d{1,5})?)*$"
          description: |
            Comma-separated ports / port-ranges (e.g., `"22,80-81,8000"`).
            **Required** when `scan_method=TCP_SYN`; **must not** be set
            when `scan_method=ICMP`.
    NetworkMapperScanningScheduler:
      type: object
      additionalProperties: false
      required:
      - method
      - time
      description: |
        Scanning scheduler — three discriminated cases driven by
        `method`. `daily` permits only `time`; `weekly` requires
        `day_of_week`; `monthly` requires both `day_of_week` and `week`.
      properties:
        method:
          type: string
          enum:
          - daily
          - weekly
          - monthly
        time:
          type: string
          pattern: "^([01]\\d|2[0-3]):[0-5]\\d$"
        day_of_week:
          type: string
          enum:
          - sun
          - mon
          - tue
          - wed
          - thu
          - fri
          - sat
          nullable: true
        week:
          type: string
          enum:
          - 1st
          - 2nd
          - 3rd
          - 4th
          - last
          nullable: true
```

## The NetworkMapperGetConfigResponse object

```yaml
components:
  schemas:
    NetworkMapperGetConfigResponse:
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - network_mapper_parameters
      description: |
        GET-config response for the `network_mapper` applet. The scheduler
        `method` is rendered in the user-friendly form
        (`Run daily` / `Run weekly` / `Run monthly`).
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - network_mapper
        network_mapper_parameters:
          type: object
          additionalProperties: false
          required:
          - scan_method
          - scan_requests_per_second
          - scanning_scheduler
          properties:
            scan_method:
              type: string
              enum:
              - ICMP
              - TCP_SYN
            scan_requests_per_second:
              type: integer
            scanning_scheduler:
              type: object
              additionalProperties: false
              required:
              - method
              - time
              properties:
                method:
                  type: string
                  enum:
                  - Run daily
                  - Run weekly
                  - Run monthly
                time:
                  type: string
                day_of_week:
                  type: string
                  enum:
                  - sun
                  - mon
                  - tue
                  - wed
                  - thu
                  - fri
                  - sat
                  nullable: true
                week:
                  type: string
                  enum:
                  - 1st
                  - 2nd
                  - 3rd
                  - 4th
                  - last
                  nullable: true
            scanned_ranges:
              type: array
              items:
                type: string
            ports:
              type: string
              nullable: true
```

## The LocalAgentProxy object

```yaml
components:
  schemas:
    LocalAgentProxy:
      type: object
      additionalProperties: false
      required:
      - enabled
      description: |
        Local-agent proxy sub-configuration. When `enabled=true`, `port`
        is required. When `enabled=false`, `port` and `listening_interface`
        must be omitted (or left as defaults).
      properties:
        enabled:
          type: boolean
        port:
          type: string
          default: ''
          description: Numeric string in `[1, 65535]`. Empty when proxy disabled.
        listening_interface:
          type: string
          default: all
          description: |
            `"all"`, a valid IPv4/IPv6 address, or an interface name
            (letters, digits, `.`, `:`, `_`, `-`; up to 64 chars).
```

## The LocalAgentSettingsConfig object

```yaml
components:
  schemas:
    LocalAgentSettingsConfig:
      type: object
      additionalProperties: false
      description: |
        At least one of `proxy.enabled` or `caching` must be `true`,
        otherwise the activation request is rejected.
      properties:
        request_data:
          type: object
          properties:
            proxy:
              "$ref": "#/components/schemas/LocalAgentProxy"
            caching:
              type: boolean
              default: false
    LocalAgentProxy:
      type: object
      additionalProperties: false
      required:
      - enabled
      description: |
        Local-agent proxy sub-configuration. When `enabled=true`, `port`
        is required. When `enabled=false`, `port` and `listening_interface`
        must be omitted (or left as defaults).
      properties:
        enabled:
          type: boolean
        port:
          type: string
          default: ''
          description: Numeric string in `[1, 65535]`. Empty when proxy disabled.
        listening_interface:
          type: string
          default: all
          description: |
            `"all"`, a valid IPv4/IPv6 address, or an interface name
            (letters, digits, `.`, `:`, `_`, `-`; up to 64 chars).
```

## The LocalAgentSettingsGetConfigResponse object

```yaml
components:
  schemas:
    LocalAgentSettingsGetConfigResponse:
      description: 'GET-config response for the `local_agent_settings` applet.

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - proxy
      - caching
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - local_agent_settings
        proxy:
          type: object
          additionalProperties: false
          required:
          - enabled
          - port
          properties:
            enabled:
              type: boolean
            port:
              type: string
            listening_interface:
              type: string
              default: all
        caching:
          type: boolean
          default: false
```
