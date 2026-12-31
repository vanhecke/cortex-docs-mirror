# Models
Applies to: XSIAM XDR CLOUD
src: xsiam-api/netscan/models, xdr-api/netscan/models, cortex-cloud-api/netscan/models

## The AssetGroup object

Schemas:
- `AssetGroup` (object)
  - `count` (integer)
  - `id` (integer, required)
  - `name` (string)

## The ScanTime object

Schemas:
- `ScanTime` (object): Time of day specification for scan scheduling
  - Time of day specification for scan scheduling
  - `hour` (integer, required, minimum 0, maximum 23): Hour of the day (0-23)
  - `minute` (integer, required, minimum 0, maximum 59): Minute of the hour (0-59)
  - `second` (integer, required, minimum 0, maximum 59): Second of the minute (0-59)

## The FieldAndMessage object

Schemas:
- `FieldAndMessage` (object): Field-level error detail
  - Field-level error detail
  - `field` (string): Name of the field that caused the error
  - `message` (string): Error message for the field

## The ErrorMetadata object

Schemas:
- `ErrorMetadata` (object): Additional error context with field-level details
  - Additional error context with field-level details
  - `err_extra` (array of `FieldAndMessage`): List of field-level error details
- `FieldAndMessage` (object): Field-level error detail
  - Field-level error detail
  - `field` (string): Name of the field that caused the error
  - `message` (string): Error message for the field

## The ErrorResponseBody object

Schemas:
- `ErrorMetadata` (object): Additional error context with field-level details
  - Additional error context with field-level details
  - `err_extra` (array of `FieldAndMessage`): List of field-level error details
- `ErrorResponseBody` (object): Standard error response returned for all error status codes
  - Standard error response returned for all error status codes
  - `err_msg` (string, required): Human-readable error message
  - `metadata` (`ErrorMetadata`)
- `FieldAndMessage` (object): Field-level error detail
  - Field-level error detail
  - `field` (string): Name of the field that caused the error
  - `message` (string): Error message for the field

## The ScanSettingsPayload object

Schemas:
- `ScanSettingsPayload` (object): Scan engine settings controlling port scanning, timeouts, and host discovery behavior
  - Scan engine settings controlling port scanning, timeouts, and host discovery behavior
  - `alive_test_methods` (array of string, items enum: arp, icmp, tcp_ack, tcp_syn, consider_alive): Methods to test if hosts are alive
  - `alive_test_ports` (string): Ports to use for alive testing (comma-separated or ranges)
  - `auth_port_ssh` (integer, minimum 1, maximum 65535): SSH authentication port
  - `checks_read_timeout` (integer, minimum 1): Checks read timeout in minutes
  - `disable_cgi_cache` (string, enum: 0, 1): Disable CGI cache (`0` = enabled, `1` = disabled)
  - `disable_win_cmd_exec` (string, enum: 0, 1): Disable Windows command execution (`0` = disabled, `1` = enabled)
  - `disable_wmi_search` (string, enum: 0, 1): Disable WMI search (`0` = disabled, `1` = enabled)
  - `exclude_fragile_devices` (string, enum: 0, 1): Exclude fragile devices (`0` = disabled, `1` = enabled)
  - `exclude_printers` (string, enum: 0, 1): Exclude printers (`0` = disabled, `1` = enabled)
  - `expand_vhosts` (string, enum: 0, 1): Expand virtual hosts (`0` = disabled, `1` = enabled)
  - `max_checks` (integer, minimum 1): Maximum number of checks per host
  - `max_hosts` (integer, minimum 1): Maximum number of hosts to scan simultaneously
  - `non_simult_ports` (string): Ports that should not be scanned simultaneously (comma-separated)
  - `open_sock_max_attempts` (integer, minimum 1): Maximum attempts to open socket
  - `optimize_test` (string, enum: 0, 1): Optimize test execution (`0` = disabled, `1` = enabled)
  - `plugins_timeout` (integer, minimum 1): Plugin timeout in minutes
  - `port_list_id` (integer, required, minimum 1): Port list ID to use
  - `safe_checks` (string, enum: 0, 1): Enable safe checks (`0` = disabled, `1` = enabled)
  - `scan_ports` (array of object, required): Custom list of ports to scan (overrides `port_list_id` if provided)
  - `scanner_plugins_timeout` (integer, minimum 1): Scanner plugins timeout in seconds
  - `strict_unauthenticated` (string, enum: 0, 1): Strict unauthenticated mode (`0` = disabled, `1` = enabled)
  - `timeout_retry` (integer, minimum 0): Number of timeout retries

## The ScanDefinitionPayload object

Schemas:
- `AssetGroup` (object)
  - `count` (integer)
  - `id` (integer, required)
  - `name` (string)
- `ScanDefinitionPayload` (): Complete scan definition including scan settings, targets, schedule, and credentials
  - allOf:
    - `ScanSettingsPayload`
    - `asset_groups` (array of `AssetGroup`)
    - `credential_ids` (array of integer, required): Array of credential IDs for authenticated scanning
    - `definition_id` (integer): ID of existing definition (for updates)
    - `description` (string, required, maxLength 500): Description of the scan definition
    - `enable_report` (boolean, required): Whether to enable scan reporting
    - `excluded_targets` (array of string, required): Array of excluded targets
    - `name` (string, required, minLength 1, maxLength 100): Name of the scan definition
    - `network` (integer, required, minimum 1): Network ID
    - `network_scanner_ids` (array of string uuid, required, minItems 1): Array of network scanner UUIDs to use for this scan
    - `override_target_exclusions` (boolean, required): Whether to override global target exclusions
    - `schedule_cadence` (string, required, enum: DAILY, WEEKLY, MONTHLY, ONCE): Schedule cadence frequency
    - `schedule_dates` (array of integer, required): Array of scheduled dates (for monthly cadence)
    - `schedule_days` (integer, required, minimum 0, maximum 127): Scheduled days as bitmask (127 = all days)
    - `schedule_quiet_hours` (array of object, required): Array of quiet hours periods when scanning should not run
      - `end` (`ScanTime`, required)
      - `start` (`ScanTime`, required)
    - `schedule_start_date` (integer int64, required, minimum 0): Schedule start date as Unix timestamp in milliseconds
    - `schedule_time` (`ScanTime`, required)
    - `schedule_timezone` (string, required): Timezone for scheduling (IANA timezone format)
    - `target_ids` (array of integer, required): Array of target group IDs
    - `targets` (array of string, required): Array of target hosts or IP ranges (CIDR notation)
    - `vt_config_id` (integer, required, minimum 1): Vulnerability test configuration template ID
  - (): Complete scan definition including scan settings, targets, schedule, and credentials
- `ScanSettingsPayload` (object): Scan engine settings controlling port scanning, timeouts, and host discovery behavior
  - Scan engine settings controlling port scanning, timeouts, and host discovery behavior
  - `alive_test_methods` (array of string, items enum: arp, icmp, tcp_ack, tcp_syn, consider_alive): Methods to test if hosts are alive
  - `alive_test_ports` (string): Ports to use for alive testing (comma-separated or ranges)
  - `auth_port_ssh` (integer, minimum 1, maximum 65535): SSH authentication port
  - `checks_read_timeout` (integer, minimum 1): Checks read timeout in minutes
  - `disable_cgi_cache` (string, enum: 0, 1): Disable CGI cache (`0` = enabled, `1` = disabled)
  - `disable_win_cmd_exec` (string, enum: 0, 1): Disable Windows command execution (`0` = disabled, `1` = enabled)
  - `disable_wmi_search` (string, enum: 0, 1): Disable WMI search (`0` = disabled, `1` = enabled)
  - `exclude_fragile_devices` (string, enum: 0, 1): Exclude fragile devices (`0` = disabled, `1` = enabled)
  - `exclude_printers` (string, enum: 0, 1): Exclude printers (`0` = disabled, `1` = enabled)
  - `expand_vhosts` (string, enum: 0, 1): Expand virtual hosts (`0` = disabled, `1` = enabled)
  - `max_checks` (integer, minimum 1): Maximum number of checks per host
  - `max_hosts` (integer, minimum 1): Maximum number of hosts to scan simultaneously
  - `non_simult_ports` (string): Ports that should not be scanned simultaneously (comma-separated)
  - `open_sock_max_attempts` (integer, minimum 1): Maximum attempts to open socket
  - `optimize_test` (string, enum: 0, 1): Optimize test execution (`0` = disabled, `1` = enabled)
  - `plugins_timeout` (integer, minimum 1): Plugin timeout in minutes
  - `port_list_id` (integer, required, minimum 1): Port list ID to use
  - `safe_checks` (string, enum: 0, 1): Enable safe checks (`0` = disabled, `1` = enabled)
  - `scan_ports` (array of object, required): Custom list of ports to scan (overrides `port_list_id` if provided)
  - `scanner_plugins_timeout` (integer, minimum 1): Scanner plugins timeout in seconds
  - `strict_unauthenticated` (string, enum: 0, 1): Strict unauthenticated mode (`0` = disabled, `1` = enabled)
  - `timeout_retry` (integer, minimum 0): Number of timeout retries
- `ScanTime` (object): Time of day specification for scan scheduling
  - Time of day specification for scan scheduling
  - `hour` (integer, required, minimum 0, maximum 23): Hour of the day (0-23)
  - `minute` (integer, required, minimum 0, maximum 59): Minute of the hour (0-59)
  - `second` (integer, required, minimum 0, maximum 59): Second of the minute (0-59)

## The ScanActionResponse object

Schemas:
- `ScanActionResponse` (object): Response returned after a scan action (launch, pause, resume, or abort)
  - Response returned after a scan action (launch, pause, resume, or abort)
  - `DATA` (string, required): Action result message

## The ScanStatusResponse object

Schemas:
- `ScanStatusResponse` (object): Response containing the current status of a scan run
  - Response containing the current status of a scan run
  - `DATA` (string, required): Scan status message
