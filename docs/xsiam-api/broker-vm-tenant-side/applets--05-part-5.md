# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 5 of 9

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
  parameters:
    DeviceIdPath:
      name: device_id
      in: path
      required: true
      description: The broker device identifier as returned by `getBrokers`.
      schema:
        type: string
        minLength: 1
    AppletNamePath:
      name: applet_name
      in: path
      required: true
      description: |
        PAPI applet identifier. The set is closed; an unknown value
        yields `400`. Each applet's request and GET-response shapes are
        defined by the matching `<Applet>Config` and
        `<Applet>GetConfigResponse` schemas under `components/schemas/`.
      schema:
        "$ref": "#/components/schemas/AppletName"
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
    KafkaConfig:
      description: 'Request body for the `kafka` applet — wraps a non-empty list of Kafka server connections.

        '
      type: object
      additionalProperties: false
      required:
      - kafka_connection
      properties:
        request_data:
          type: object
          required:
          - kafka_connection
          properties:
            kafka_connection:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/KafkaConnection"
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
    DbCollectorConfig:
      description: 'Request body for the `db` applet — wraps a non-empty list of database server entries (`database_connection`).

        '
      type: object
      additionalProperties: false
      required:
      - database_connection
      properties:
        request_data:
          type: object
          required:
          - database_connection
          properties:
            database_connection:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/DbServerEntry"
    DbServerEntry:
      type: object
      additionalProperties: false
      required:
      - connection
      - host
      - port
      - username
      - password
      - database_query
      description: |
        A single database connection. `database` is required for every
        driver except `Oracle`, which uses `service_name` instead.
      properties:
        connection:
          type: string
          enum:
          - MySQL
          - PostgreSQL
          - MSSQL
          - Oracle
          description: Database driver.
        description:
          type: string
          default: ''
        host:
          type: string
        port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
        database:
          type: string
          nullable: true
        service_name:
          type: string
          nullable: true
          description: Required (and `database` must be unset) when `connection=Oracle`.
        enable_ssl:
          type: boolean
          default: false
        username:
          type: string
        password:
          type: string
          format: password
        authentication_method:
          type: string
          enum:
          - SQL Server
          - Kerberos
          - Kerberos / NTLM
          default: SQL Server
          description: |
            MSSQL-only. Any non-default value requires `connection=MSSQL`.
            `Kerberos` requires `username` in UPN form (`user@REALM`);
            `Kerberos / NTLM` accepts UPN or `DOMAIN\user`.
        database_query:
          type: array
          minItems: 1
          items:
            "$ref": "#/components/schemas/DbQueryConf"
    DbQueryConf:
      type: object
      additionalProperties: false
      required:
      - sql_query
      - collect_every
      description: |
        A single database query within a `db` server entry. Fields are
        conditionally required by `storage_method`:
        - `append` (default) — requires `rising_column`,
          `retrieval_value`, `vendor`, `product`; rejects `target_dataset`.
        - `replace` — requires `target_dataset`; rejects the four
          append-only fields.
      properties:
        sql_query:
          type: string
        collect_every:
          "$ref": "#/components/schemas/CollectEvery"
        storage_method:
          type: string
          enum:
          - append
          - replace
          default: append
        rising_column:
          type: string
          nullable: true
        retrieval_value:
          type: string
          nullable: true
        unique_ids:
          type: string
          nullable: true
        vendor:
          type: string
          nullable: true
        product:
          type: string
          nullable: true
        target_dataset:
          type: string
          nullable: true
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
    FtpConfig:
      description: 'Request body for the `ftp` applet — wraps a non-empty list of FTP / SFTP / FTPS server connections.

        '
      type: object
      additionalProperties: false
      required:
      - ftp_connection
      properties:
        request_data:
          type: object
          required:
          - ftp_connection
          properties:
            ftp_connection:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/FtpConnection"
    FtpConnection:
      description: 'A single FTP / SFTP / FTPS server connection within the `ftp` applet config. SFTP servers may authenticate with either `password` or `private_key`.

        '
      type: object
      additionalProperties: false
      required:
      - auth_method
      - host
      - port
      - folder_path
      - recursive
      - username
      - ftp_settings
      properties:
        description:
          type: string
          default: ''
        auth_method:
          type: string
          enum:
          - FTP
          - SFTP
          - FTPS
        host:
          type: string
        port:
          type: string
          pattern: "^[1-9][0-9]{0,4}$"
        folder_path:
          type: string
        recursive:
          type: string
          enum:
          - 'yes'
          - 'no'
        username:
          type: string
        password:
          type: string
          format: password
          nullable: true
          description: |
            Required for `FTP` / `FTPS` and for `SFTP` when no
            `private_key` is provided.
        private_key:
          type: string
          format: password
          nullable: true
          description: |
            PEM-encoded SSH private key (mutually exclusive with
            `password` for `SFTP`).
        ftp_settings:
          oneOf:
          - "$ref": "#/components/schemas/FtpSettings"
          - type: array
            minItems: 1
            items:
              "$ref": "#/components/schemas/FtpSettings"
          description: |
            Per-server scan settings. The wire accepts a single object
            or a one-element list — the backend normalizes either to a
            single-element list.
    FtpSettings:
      type: object
      additionalProperties: false
      required:
      - collect_every
      - after_files_uploaded
      - include
      - log_format
      - vendor
      - product
      description: 'Per-server FTP scan settings (always batch mode for FTP).

        '
      properties:
        collect_every:
          "$ref": "#/components/schemas/CollectEvery"
        after_files_uploaded:
          type: string
          enum:
          - rename
          - delete
          description: |
            Action to take after a file has been uploaded. When
            `rename`, `suffix` is required.
        suffix:
          type: string
          nullable: true
        include:
          type: string
          description: Glob (or comma-separated list) of files to include.
        exclude:
          type: string
          default: ''
        log_format:
          type: string
          enum:
          - JSON
          - CSV
          - TSV
          - PSV
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
        num_lines_to_skip:
          oneOf:
          - type: integer
            minimum: 0
          - type: string
            pattern: "^[0-9]+$"
          default: 0
          description: |
            Header lines to skip. Accepted as int or numeric string per
            the request validator.
        vendor:
          type: string
        product:
          type: string
    FileConfig:
      description: 'Request body for the `file` (generic shared-folder Log Collector) applet — wraps a non-empty list of shared-folder connections.

        '
      type: object
      additionalProperties: false
      required:
      - shared_folder_connection
      properties:
        request_data:
          type: object
          required:
          - shared_folder_connection
          properties:
            shared_folder_connection:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/SharedFolderConnection"
    SharedFolderConnection:
      description: 'A single shared-folder (CIFS/NFS) connection within the `file` applet config.

        '
      type: object
      additionalProperties: false
      required:
      - folder_path
      - recursive
      - username
      - password
      - file_settings
      properties:
        description:
          type: string
          default: ''
        folder_path:
          type: string
        recursive:
          type: boolean
        username:
          type: string
        password:
          type: string
          format: password
        file_settings:
          oneOf:
          - "$ref": "#/components/schemas/FileSettings"
          - type: array
            minItems: 1
            items:
              "$ref": "#/components/schemas/FileSettings"
    FileSettings:
      type: object
      additionalProperties: false
      required:
      - mode
      - include
      - log_format
      description: |
        Per-file scan configuration within a shared-folder entry of the
        `file` applet. `mode=tail` requires `vendor` and `product`;
        `mode=batch` requires `collect_every` and (when
        `after_files_uploaded=rename`) `suffix`.
      properties:
        mode:
          type: string
          enum:
          - tail
          - batch
          default: tail
        include:
          type: string
          description: Glob (or comma-separated list) of files to include.
        exclude:
          type: string
          default: ''
        log_format:
          type: string
          enum:
          - JSON
          - CSV
          - TSV
          - PSV
          - CEF
          - LEEF
          - CISCO
          - CORELIGHT
          - RAW
        num_lines_to_skip:
          type: integer
          minimum: 0
          default: 0
        consumer_group:
          type: string
          default: ''
        vendor:
          type: string
          nullable: true
        product:
          type: string
          nullable: true
        collect_every:
          "$ref": "#/components/schemas/CollectEvery"
        after_files_uploaded:
          type: string
          enum:
          - rename
          - delete
          description: Only meaningful when `mode=batch`.
        suffix:
          type: string
          nullable: true
        storage_method:
          type: string
          enum:
          - append
          - replace
          default: append
        target_dataset:
          type: string
          nullable: true
    CsvConfig:
      description: 'Request body for the `csv` applet — wraps `csv_parameters` (mounter folders + monitored CSV files).

        '
      type: object
      additionalProperties: false
      required:
      - csv_parameters
      properties:
        request_data:
          type: object
          required:
          - csv_parameters
          properties:
            csv_parameters:
              "$ref": "#/components/schemas/CsvParameters"
    CsvParameters:
      description: 'Inner container for the `csv` applet — joins mounter folders with the monitored CSV files that scan them.

        '
      type: object
      additionalProperties: false
      required:
      - mounter_folders
      - monitored_csv_files
      properties:
        mounter_folders:
          type: array
          minItems: 1
          items:
            "$ref": "#/components/schemas/MounterFolder"
        monitored_csv_files:
          type: array
          minItems: 1
          items:
            "$ref": "#/components/schemas/MonitoredCsvFile"
    MounterFolder:
      type: object
      additionalProperties: false
      required:
      - folder_path
      description: |
        A CIFS / NFS mount target. For CIFS / SMB shares both `username`
        and `password` are required (the masked sentinel `******` is
        accepted to round-trip a GET → modified PUT without re-supplying
        the password). NFS shares may omit both.
      properties:
        description:
          type: string
          default: ''
        folder_path:
          type: string
        recursive:
          type: string
          enum:
          - 'yes'
          - 'no'
          default: 'no'
        username:
          type: string
          default: ''
        password:
          type: string
          format: password
          default: ''
    MonitoredCsvFile:
      description: 'A single monitored CSV file glob within the `csv` applet config. The `folder` field must reference one of `mounter_folders[].folder_path`.

        '
      type: object
      additionalProperties: false
      required:
      - folder
      - files
      - target_dataset
      properties:
        folder:
          type: string
          description: Must reference one of `mounter_folders[].folder_path`.
        files:
          type: string
          description: Glob (or comma-separated list) of files to monitor.
        exclude:
          type: string
          default: ''
        tags:
          type: string
          default: ''
        target_dataset:
          type: string
    WecConfig:
      description: 'Request body for the `wec` (Windows Event Collector) applet — wraps the TLS floor and the non-empty list of collected event subscriptions.

        '
      type: object
      additionalProperties: false
      required:
      - collected_events
      properties:
        request_data:
          type: object
          required:
          - collected_events
          properties:
            min_tls_ver:
              oneOf:
              - type: boolean
              - type: string
                enum:
                - '1.0'
                - '1.2'
              default: true
              description: |
                TLS floor. Wire shape is **either** a boolean (`true` =
                TLS 1.2, `false` = TLS 1.0 — the internal representation) or
                the spec string `"1.0"` / `"1.2"`. Both forms are accepted
                on input; the GET response returns the string form.
            collected_events:
              type: array
              minItems: 1
              items:
                "$ref": "#/components/schemas/WecCollectedEvent"
    WecCollectedEvent:
      description: 'One Windows event subscription entry. `event_ids` is required when `event_ids_group` is `Included` or `Excluded`; must be absent when it''s `All`.

        '
      type: object
      additionalProperties: false
      required:
      - source
      - min_event_level
      properties:
        source:
          type: string
          description: |
            Windows event source name (e.g., `Security`, `Application`,
            `System`).
        min_event_level:
          type: string
          enum:
          - Critical
          - Error
          - Warning
          - Information
          - Verbose
          description: |
            Minimum event level to collect. `Informational` is accepted
            as an alias for `Information`.
        event_ids_group:
          type: string
          enum:
          - All
          - Included
          - Excluded
          default: All
        event_ids:
          type: array
          nullable: true
          description: |
            Required when `event_ids_group` is `Included` or `Excluded`;
            must be omitted (or `null`) when `event_ids_group` is `All`.
            Entries are strings — individual event IDs (`"4624"`) or
            ranges (`"4778-4803"`).
          items:
            type: string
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
    NotFound:
      description: The targeted resource does not exist.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Conflict:
      description: |
        The action cannot proceed in the current state — most commonly,
        the broker is disconnected, or an applet is not in the required
        active/inactive state.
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
  "/public_api/v1/brokers/{device_id}/applets/{applet_name}/config/":
    post:
      tags:
      - applets
      operationId: editApplet
      summary: Edit an applet's configuration
      description: |
        Replace the configuration of an **already-active** applet on a
        broker. The request body shape is determined by `applet_name`
        — see the `oneOf` under `requestBody.content.schema`.

        The endpoint is **destructive**: the new configuration replaces
        the prior one in full. Use [`getApplet`](#operation/getApplet)
        first to fetch the current shape, mutate it locally, then
        submit. Sensitive fields such as passwords / SSH keys / private
        keys are returned masked or omitted by `getApplet`, so partial
        edits work as long as you either re-supply the secret or leave
        the masked sentinel verbatim.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `400 Bad Request` — `applet_name` is not one of the supported
          applets, or the body fails Pydantic validation for the
          targeted applet's schema.
        - `404 Not Found` — broker is unknown.
        - `409 Conflict` — broker is disconnected, or applet is not
          currently active (use `activate` instead).
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      - "$ref": "#/components/parameters/AppletNamePath"
      requestBody:
        required: true
        description: New configuration; shape determined by `applet_name`.
        content:
          application/json:
            schema:
              oneOf:
              - "$ref": "#/components/schemas/SyslogConfig"
              - "$ref": "#/components/schemas/KafkaConfig"
              - "$ref": "#/components/schemas/DbCollectorConfig"
              - "$ref": "#/components/schemas/FtpConfig"
              - "$ref": "#/components/schemas/FileConfig"
              - "$ref": "#/components/schemas/CsvConfig"
              - "$ref": "#/components/schemas/WecConfig"
              - "$ref": "#/components/schemas/NetflowConfig"
              - "$ref": "#/components/schemas/NetworkMapperConfig"
              - "$ref": "#/components/schemas/LocalAgentSettingsConfig"
      responses:
        '200':
          description: |
            Edit accepted. The configuration is applied **asynchronously** —
            the body is an acknowledgement `{ "status": "activating" }`, not
            the applied config. Poll [`getApplet`](#operation/getApplet) (or
            [`getBrokers`](#operation/getBrokers)) to observe the config once
            it has been applied.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    type: object
                    description: |
                      Async acknowledgement payload, e.g.
                      `{ "status": "activating" }`.
                    additionalProperties: true
        '400':
          "$ref": "#/components/responses/BadRequest"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
