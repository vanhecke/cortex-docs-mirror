# Models

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/models
Applies to: Cortex XSIAM, Cortex XDR
Part: 7 of 8

## The FileConfig object

```yaml
components:
  schemas:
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

## The FileGetConfigResponse object

```yaml
components:
  schemas:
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

## The MounterFolder object

```yaml
components:
  schemas:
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
```

## The MonitoredCsvFile object

```yaml
components:
  schemas:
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
```

## The CsvParameters object

```yaml
components:
  schemas:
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
```

## The CsvConfig object

```yaml
components:
  schemas:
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
```

## The CsvGetConfigResponse object

```yaml
components:
  schemas:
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
```

## The WecCollectedEvent object

```yaml
components:
  schemas:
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
```

## The WecConfig object

```yaml
components:
  schemas:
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
```

