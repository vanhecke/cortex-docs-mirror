# Models

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 6 of 8

## The FtpSettings object

```yaml
components:
  schemas:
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

## The FtpConnection object

```yaml
components:
  schemas:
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

## The FtpConfig object

```yaml
components:
  schemas:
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

## The FtpGetConfigResponse object

```yaml
components:
  schemas:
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

## The FileSettings object

```yaml
components:
  schemas:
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

## The SharedFolderConnection object

```yaml
components:
  schemas:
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

