# Models

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/models
Part: 4 of 8
## The LogBundleGenerateResponse object

```yaml
components:
  schemas:
    LogBundleGenerateResponse:
      description: 'Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).

        '
      type: object
      required:
      - code
      - status
      properties:
        code:
          type: string
          enum:
          - LogRequestSubmitted
          - LogRequestAlreadyInProgress
          description: |
            `LogRequestSubmitted` — a new bundle request was enqueued.
            `LogRequestAlreadyInProgress` — a prior request is still in
            flight and was not duplicated.
        status:
          type: boolean
          description: Always `true` for this endpoint; reserved for parity with the legacy log-status payload.
```

## The LogBundleStatusResponse object

```yaml
components:
  schemas:
    LogBundleStatusResponse:
      description: 'Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.

        '
      type: object
      required:
      - code
      - status
      - log_collection_time
      properties:
        code:
          type: string
          enum:
          - LogRequestInProgress
          - LogRequestSucceeded
          - LogRequestTimedout
          - LogBundleCollectionInVMFailed
          description: |
            Status of the most recent log-bundle request. See the
            endpoint description for the meaning of each value.
        status:
          type: boolean
          description: |
            `true` only when the bundle is ready for download
            (`LogRequestSucceeded`); `false` for in-progress and all
            failure states. Key off `code` rather than `status` to
            distinguish in-progress from failure.
        log_collection_time:
          type: integer
          format: int64
          nullable: true
          description: |
            Unix epoch timestamp, in milliseconds, of when the broker
            finished collecting the bundle. `null` when the bundle has not
            yet completed (or the request failed before completion).
        bundle_id:
          type: string
          nullable: true
          description: |
            Identifier of the collected bundle, of the form
            `LOGS-<device_id>-<epoch_ms>`. `null` until collection
            succeeds.
```

## The AppletName object

```yaml
components:
  schemas:
    AppletName:
      type: string
      description: |
        Closed set of supported PAPI applet identifiers. Each applet has
        its own request and response schema, keyed by this value.
      enum:
      - syslog
      - kafka
      - db
      - ftp
      - file
      - csv
      - wec
      - netflow
      - network_mapper
      - local_agent_settings
```

## The AppletDeactivateRequest object

```yaml
components:
  schemas:
    AppletDeactivateRequest:
      type: object
      additionalProperties: false
      description: |
        Optional body for [`deactivateApplet`](#operation/deactivateApplet).
        The body itself is optional; when absent or `save_config` is
        omitted, the broker preserves the applet's prior configuration so
        a later `activate` without a body restores it.
      properties:
        save_config:
          type: boolean
          default: true
          description: |
            `true` (default) — preserve the applet's current configuration
            for later reactivation. `false` — drop the configuration; a
            subsequent `activate` requires a full body.
```

## The DownloadWefCertRequest object

```yaml
components:
  schemas:
    DownloadWefCertRequest:
      description: 'Body for `downloadWefCert`. The `password` (min 5 chars, at least one special character), nested inside `request_data`, is the PFX export password.

        '
      type: object
      additionalProperties: false
      required:
      - request_data
      properties:
        request_data:
          type: object
          additionalProperties: false
          required:
          - password
          properties:
            password:
              type: string
              format: password
              minLength: 5
              description: |
                Export password applied to the PFX archive returned to the
                caller. The password protects the embedded private key on
                the wire. Must be at least 5 characters and contain at
                least one special character.
```

## The CollectEvery object

```yaml
components:
  schemas:
    CollectEvery:
      type: object
      description: |
        Batch-mode collection schedule. `number` is a positive-integer
        string; `units` selects the time unit.
      required:
      - number
      - units
      additionalProperties: false
      properties:
        number:
          type: string
          pattern: "^[1-9][0-9]*$"
          description: Positive integer as a string (e.g., `"15"`).
        units:
          type: string
          enum:
          - seconds
          - minutes
          - hours
```

## The SyslogNetworkSetting object

```yaml
components:
  schemas:
    SyslogNetworkSetting:
      type: object
      additionalProperties: false
      description: |
        A single network-setting entry within a syslog data source — maps a
        source network to a vendor/product/format triple. All four fields
        are optional; defaults realize the “autodetect” sentinels (`"Any"`
        / `"auto"`).
      properties:
        source_network:
          type: string
          default: Any
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`). CIDR networks are
            canonicalized (host bits cleared) so semantically equal inputs
            collapse to a single key in the broker's internal mapping.
        format:
          type: string
          enum:
          - auto
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
          default: auto
        vendor:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
        product:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
```

## The SyslogDataSource object

```yaml
components:
  schemas:
    SyslogDataSource:
      type: object
      additionalProperties: false
      required:
      - protocol
      - port
      description: |
        A syslog data source — a (protocol, port) binding with one or
        more `network_settings`. Cert material is required iff
        `protocol = "secure_TCP"`.
      properties:
        protocol:
          type: string
          enum:
          - udp
          - tcp
          - secure_TCP
        port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
          description: Numeric string in `[1, 65535]`.
        network_settings:
          type: array
          minItems: 1
          description: |
            At least one entry. Within a single data source, every
            `source_network` value must be unique.
          items:
            "$ref": "#/components/schemas/SyslogNetworkSetting"
        server_cert:
          type: string
          description: PEM-encoded server certificate (required for `secure_TCP`).
        private_key:
          type: string
          format: password
          description: PEM-encoded private key (required for `secure_TCP`).
        ca_cert:
          type: string
          description: PEM-encoded CA bundle (optional for `secure_TCP`).
        min_tls_ver:
          type: string
          enum:
          - '1.0'
          - '1.2'
          description: Minimum TLS version (only meaningful for `secure_TCP`).
    SyslogNetworkSetting:
      type: object
      additionalProperties: false
      description: |
        A single network-setting entry within a syslog data source — maps a
        source network to a vendor/product/format triple. All four fields
        are optional; defaults realize the “autodetect” sentinels (`"Any"`
        / `"auto"`).
      properties:
        source_network:
          type: string
          default: Any
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`). CIDR networks are
            canonicalized (host bits cleared) so semantically equal inputs
            collapse to a single key in the broker's internal mapping.
        format:
          type: string
          enum:
          - auto
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
          default: auto
        vendor:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
        product:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
```

## The SyslogConfig object

```yaml
components:
  schemas:
    SyslogConfig:
      type: object
      additionalProperties: false
      required:
      - syslog_data_sources
      description: |
        Request body for the `syslog` applet. Every
        `(protocol, port)` pair must be unique across
        `syslog_data_sources`.
      properties:
        request_data:
          type: object
          required:
          - syslog_data_sources
          properties:
            syslog_data_sources:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/SyslogDataSource"
    SyslogDataSource:
      type: object
      additionalProperties: false
      required:
      - protocol
      - port
      description: |
        A syslog data source — a (protocol, port) binding with one or
        more `network_settings`. Cert material is required iff
        `protocol = "secure_TCP"`.
      properties:
        protocol:
          type: string
          enum:
          - udp
          - tcp
          - secure_TCP
        port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
          description: Numeric string in `[1, 65535]`.
        network_settings:
          type: array
          minItems: 1
          description: |
            At least one entry. Within a single data source, every
            `source_network` value must be unique.
          items:
            "$ref": "#/components/schemas/SyslogNetworkSetting"
        server_cert:
          type: string
          description: PEM-encoded server certificate (required for `secure_TCP`).
        private_key:
          type: string
          format: password
          description: PEM-encoded private key (required for `secure_TCP`).
        ca_cert:
          type: string
          description: PEM-encoded CA bundle (optional for `secure_TCP`).
        min_tls_ver:
          type: string
          enum:
          - '1.0'
          - '1.2'
          description: Minimum TLS version (only meaningful for `secure_TCP`).
    SyslogNetworkSetting:
      type: object
      additionalProperties: false
      description: |
        A single network-setting entry within a syslog data source — maps a
        source network to a vendor/product/format triple. All four fields
        are optional; defaults realize the “autodetect” sentinels (`"Any"`
        / `"auto"`).
      properties:
        source_network:
          type: string
          default: Any
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`). CIDR networks are
            canonicalized (host bits cleared) so semantically equal inputs
            collapse to a single key in the broker's internal mapping.
        format:
          type: string
          enum:
          - auto
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
          default: auto
        vendor:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
        product:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
```

## The SyslogGetConfigResponse object

```yaml
components:
  schemas:
    SyslogGetConfigResponse:
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - syslog_data_sources
      description: |
        GET-config response for the `syslog` applet. Cert payloads
        (`server_cert`, `private_key`, `ca_cert`) are write-only and are
        intentionally omitted; `min_tls_ver` is echoed for `secure_TCP`
        entries so a GET → unmodified PUT round-trip preserves the
        stored TLS floor.
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - syslog
        syslog_data_sources:
          type: array
          description: May be empty if the applet has been activated with no rows yet.
          items:
            type: object
            additionalProperties: false
            required:
            - protocol
            - port
            - network_settings
            properties:
              protocol:
                type: string
                enum:
                - udp
                - tcp
                - secure_TCP
              port:
                type: string
              network_settings:
                type: array
                items:
                  "$ref": "#/components/schemas/SyslogNetworkSetting"
              min_tls_ver:
                type: string
                enum:
                - '1.0'
                - '1.2'
                nullable: true
    SyslogNetworkSetting:
      type: object
      additionalProperties: false
      description: |
        A single network-setting entry within a syslog data source — maps a
        source network to a vendor/product/format triple. All four fields
        are optional; defaults realize the “autodetect” sentinels (`"Any"`
        / `"auto"`).
      properties:
        source_network:
          type: string
          default: Any
          description: |
            IPv4 address, IPv4 CIDR network, or the literal `"Any"`
            (case-insensitive, normalized to `"Any"`). CIDR networks are
            canonicalized (host bits cleared) so semantically equal inputs
            collapse to a single key in the broker's internal mapping.
        format:
          type: string
          enum:
          - auto
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
          default: auto
        vendor:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
        product:
          type: string
          default: auto
          description: ASCII alphanumerics, hyphens, and underscores only.
```

## The KafkaTopicCollection object

```yaml
components:
  schemas:
    KafkaTopicCollection:
      description: 'One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.

        '
      type: object
      additionalProperties: false
      required:
      - log_format
      - topics
      - vendor
      - product
      properties:
        topic_subscription_method:
          type: string
          enum:
          - list_topics
          - REGEX
          default: list_topics
          description: |
            Topic selection strategy. Note the intentional mixed casing:
            `list_topics` (lowercase) subscribes to an explicit topic list,
            `REGEX` (uppercase) subscribes by regex pattern. These are the
            exact wire values accepted on input and returned on output.
        log_format:
          type: string
          enum:
          - JSON
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
        topics:
          type: string
          description: |
            Topic list (when `topic_subscription_method=list_topics`) or
            regex pattern (when `topic_subscription_method=REGEX`).
            Free-form comma-separated string for the list variant.
        consumer_group:
          type: string
          default: ''
        vendor:
          type: string
        product:
          type: string
```

## The KafkaConnection object

```yaml
components:
  schemas:
    KafkaConnection:
      description: 'A single Kafka server connection within the `kafka` applet config. `ssl` requires `broker_cert` and `private_key`; `sasl` requires `username` and `password`.

        '
      type: object
      additionalProperties: false
      required:
      - bootstrap_server_list
      - auth_method
      - topics_collection
      properties:
        bootstrap_server_list:
          type: string
          description: Comma-separated `host:port` Kafka bootstrap servers.
        auth_method:
          type: string
          enum:
          - noauth
          - ssl
          - sasl
        description:
          type: string
          default: ''
        broker_cert:
          type: string
          nullable: true
          description: Base64-encoded broker certificate (PEM). Required for `ssl`.
        private_key:
          type: string
          format: password
          nullable: true
          description: Base64-encoded private key (PEM). Required for `ssl`.
        ca_cert:
          type: string
          nullable: true
          description: Base64-encoded CA certificate (PEM). Optional.
        username:
          type: string
          nullable: true
          description: SASL username (required for `sasl`).
        password:
          type: string
          format: password
          nullable: true
          description: SASL password (required for `sasl`).
        topics_collection:
          type: array
          minItems: 1
          items:
            "$ref": "#/components/schemas/KafkaTopicCollection"
    KafkaTopicCollection:
      description: 'One topic-collection entry within a Kafka connection — selects topics by list or regex and binds each to a `vendor`/`product` pair.

        '
      type: object
      additionalProperties: false
      required:
      - log_format
      - topics
      - vendor
      - product
      properties:
        topic_subscription_method:
          type: string
          enum:
          - list_topics
          - REGEX
          default: list_topics
          description: |
            Topic selection strategy. Note the intentional mixed casing:
            `list_topics` (lowercase) subscribes to an explicit topic list,
            `REGEX` (uppercase) subscribes by regex pattern. These are the
            exact wire values accepted on input and returned on output.
        log_format:
          type: string
          enum:
          - JSON
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
        topics:
          type: string
          description: |
            Topic list (when `topic_subscription_method=list_topics`) or
            regex pattern (when `topic_subscription_method=REGEX`).
            Free-form comma-separated string for the list variant.
        consumer_group:
          type: string
          default: ''
        vendor:
          type: string
        product:
          type: string
```

