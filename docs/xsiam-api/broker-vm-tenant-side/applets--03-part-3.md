# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 3 of 9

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
    KafkaGetConfigResponse:
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - kafka_connection
      description: |
        GET-config response for the `kafka` applet. `password` and
        `private_key` are write-only and are omitted from the response.
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - kafka
        kafka_connection:
          type: array
          items:
            type: object
            additionalProperties: false
            required:
            - bootstrap_server_list
            - auth_method
            - topics_collection
            properties:
              bootstrap_server_list:
                type: string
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
              ca_cert:
                type: string
                nullable: true
              username:
                type: string
                nullable: true
              topics_collection:
                type: array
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
    DbCollectorGetConfigResponse:
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - database_connection
      description: |
        GET-config response for the `db` applet. `password` is write-only
        and is omitted from the response.
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - db
        mssql_supported_authentication_methods:
          type: array
          nullable: true
          items:
            type: string
          description: |
            Capability hint. Populated by brokers that support the MSSQL
            authentication-method dropdown (>= 32.0.0); `null` on
            down-level brokers.
        database_connection:
          type: array
          items:
            type: object
            additionalProperties: false
            required:
            - connection
            - host
            - port
            - username
            properties:
              connection:
                type: string
                enum:
                - MySQL
                - PostgreSQL
                - MSSQL
                - Oracle
              description:
                type: string
                default: ''
              host:
                type: string
              port:
                type: string
              database:
                type: string
                nullable: true
              service_name:
                type: string
                nullable: true
              enable_ssl:
                type: boolean
                default: false
              username:
                type: string
              authentication_method:
                type: string
                enum:
                - SQL Server
                - Kerberos
                - Kerberos / NTLM
                default: SQL Server
                description: MSSQL-only. See request schema for cross-field rules.
              database_query:
                type: array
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
    FtpGetConfigResponse:
      description: 'GET-config response for the `ftp` applet. The `password` and `private_key` on each connection are omitted (write-only).

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - ftp_connection
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - ftp
        ftp_connection:
          type: array
          items:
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
              folder_path:
                type: string
              recursive:
                type: string
                enum:
                - 'yes'
                - 'no'
              username:
                type: string
              ftp_settings:
                type: array
                items:
                  "$ref": "#/components/schemas/FtpSettings"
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
    FileGetConfigResponse:
      description: 'GET-config response for the `file` applet. The `password` on each shared-folder connection is omitted (write-only).

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - shared_folder_connection
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - file
        shared_folder_connection:
          type: array
          items:
            type: object
            additionalProperties: false
            required:
            - folder_path
            - recursive
            - username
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
              file_settings:
                type: array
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
    CsvGetConfigResponse:
      description: 'GET-config response for the `csv` applet. The `password` field on each mounter is omitted (write-only).

        '
      type: object
      additionalProperties: false
      required:
      - device_id
      - applet
      - csv_parameters
      properties:
        device_id:
          type: string
        applet:
          type: string
          enum:
          - csv
        csv_parameters:
          type: object
          additionalProperties: false
          properties:
            mounter_folders:
              type: array
              items:
                type: object
                additionalProperties: false
                required:
                - folder_path
                - username
                properties:
                  description:
                    type: string
                    default: ''
                  folder_path:
                    type: string
                  recursive:
                    type: boolean
                    default: false
                  username:
                    type: string
            monitored_csv_files:
              type: array
              items:
                "$ref": "#/components/schemas/MonitoredCsvFile"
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
  "/public_api/v1/brokers/{device_id}/applets/{applet_name}/":
    get:
      tags:
      - applets
      operationId: getApplet
      summary: Get an applet's configuration and status
      description: |
        Return the current configuration and runtime state of a single
        applet on a single broker. The response shape is determined by
        `applet_name` — see the `oneOf` under `200.content.schema`.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `400 Bad Request` — `applet_name` is not one of the supported applets.
        - `404 Not Found` — broker is unknown.
        - `409 Conflict` — broker is disconnected.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      - "$ref": "#/components/parameters/AppletNamePath"
      responses:
        '200':
          description: |
            Applet configuration + status. The schema variant is
            selected by the `applet` discriminator field, which always
            equals the path's `applet_name`.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    oneOf:
                    - "$ref": "#/components/schemas/SyslogGetConfigResponse"
                    - "$ref": "#/components/schemas/KafkaGetConfigResponse"
                    - "$ref": "#/components/schemas/DbCollectorGetConfigResponse"
                    - "$ref": "#/components/schemas/FtpGetConfigResponse"
                    - "$ref": "#/components/schemas/FileGetConfigResponse"
                    - "$ref": "#/components/schemas/CsvGetConfigResponse"
                    - "$ref": "#/components/schemas/WecGetConfigResponse"
                    - "$ref": "#/components/schemas/NetflowGetConfigResponse"
                    - "$ref": "#/components/schemas/NetworkMapperGetConfigResponse"
                    - "$ref": "#/components/schemas/LocalAgentSettingsGetConfigResponse"
                    discriminator:
                      propertyName: applet
                      mapping:
                        syslog: "#/components/schemas/SyslogGetConfigResponse"
                        kafka: "#/components/schemas/KafkaGetConfigResponse"
                        db: "#/components/schemas/DbCollectorGetConfigResponse"
                        ftp: "#/components/schemas/FtpGetConfigResponse"
                        file: "#/components/schemas/FileGetConfigResponse"
                        csv: "#/components/schemas/CsvGetConfigResponse"
                        wec: "#/components/schemas/WecGetConfigResponse"
                        netflow: "#/components/schemas/NetflowGetConfigResponse"
                        network_mapper: "#/components/schemas/NetworkMapperGetConfigResponse"
                        local_agent_settings: "#/components/schemas/LocalAgentSettingsGetConfigResponse"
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
