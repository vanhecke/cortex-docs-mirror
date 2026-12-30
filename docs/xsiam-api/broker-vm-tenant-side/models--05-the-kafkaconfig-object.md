# Models

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 5 of 8

## The KafkaConfig object

```yaml
components:
  schemas:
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
```

## The KafkaGetConfigResponse object

```yaml
components:
  schemas:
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
```

## The DbQueryConf object

```yaml
components:
  schemas:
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
```

## The DbServerEntry object

```yaml
components:
  schemas:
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
```

## The DbCollectorConfig object

```yaml
components:
  schemas:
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
```

## The DbCollectorGetConfigResponse object

```yaml
components:
  schemas:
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
```

