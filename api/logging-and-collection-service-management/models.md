# Models
Applies to: XSIAM XDR
src: xsiam-api/logging-and-collection-service-management/models, xdr-api/logging-and-collection-service-management/models

## The GetConnectedDevicesResponse object

Schemas:
- `ConnectedDevice` (object): Represents a single NGFW device connected to CLCS.
  - Represents a single NGFW device connected to CLCS.
  - `csp_account_id` (integer, required): The CSP (Cloud Service Provider) account ID that the device belongs to.
  - `device_id` (string, required): The unique serial number of the NGFW device.
  - `region` (string, required): The cloud region where the device is deployed.
- `GetConnectedDevicesResponse` (object): The response envelope for the get connected devices operation.
  - The response envelope for the get connected devices operation.
  - `reply` (object, required): The response payload containing the list of connected devices.
    - `devices` (array of `ConnectedDevice`, required): A list of NGFW devices currently connected to CLCS. Returns an empty array if no devices are connected.

## The ConnectedDevice object

Schemas:
- `ConnectedDevice` (object): Represents a single NGFW device connected to CLCS.
  - Represents a single NGFW device connected to CLCS.
  - `csp_account_id` (integer, required): The CSP (Cloud Service Provider) account ID that the device belongs to.
  - `device_id` (string, required): The unique serial number of the NGFW device.
  - `region` (string, required): The cloud region where the device is deployed.

## The DisconnectDevicesRequest object

Schemas:
- `DisconnectDevicesRequest` (object): The request body for disconnecting NGFW devices from CLCS.
  - The request body for disconnecting NGFW devices from CLCS.
  - `request_data` (object, required): The parameters specifying which devices to disconnect.
    - `csp_account_id` (integer, required, minimum 1): The CSP (Cloud Service Provider) account ID that the devices belong to. Must be a positive integer.
    - `device_ids` (array of string, required, minItems 1, maxItems 1000, items minLength 1, items maxLength 50, items pattern `^[a-zA-Z0-9]+$`): A list of NGFW device serial numbers to disconnect. Must contain 1–1000 unique alphanumeric strings, each between 1 and 50 characters long. Items: An alphanumeric NGFW device serial number, between 1 and 50 characters.
    - `region` (string, required, minLength 1): The cloud region where the devices are deployed. Must be a non-empty string (not whitespace-only, not a numeric value).

## The DisconnectDevicesResponse object

Schemas:
- `DisconnectDevicesResponse` (object): The response envelope for the disconnect devices operation.
  - The response envelope for the disconnect devices operation.
  - `reply` (object, required): The response payload containing the IDs of successfully disconnected devices.
    - `device_ids` (array of string, required): The serial numbers of devices that were successfully disconnected. Device IDs from the request that were not found are silently omitted. Items: An alphanumeric NGFW device serial number.

## The ErrorResponse object

Schemas:
- `ErrorResponse` (object): A standard error response envelope returned when a request fails.
  - A standard error response envelope returned when a request fails.
  - `reply` (object, required): The error payload containing the status code, message, and additional detail.
    - `err_code` (integer, required): The HTTP status code of the error.
    - `err_extra` (string): Additional detail about the error, including remediation guidance where applicable.
    - `err_msg` (string, required): A short description of the error.
