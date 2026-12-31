# CLCS Management
Applies to: XSIAM XDR CLOUD
src: xsiam-api/logging-and-collection-service-management/clcs-management, xdr-api/logging-and-collection-service-management/clcs-management, cortex-cloud-api/cortex-cloud-logging-and-collection-service-management/clcs-management

The Cloud Logging and Collection Service (CLCS) Management APIs allow you to programmatically manage Next-Generation Firewalls (NGFWs) connected to your CLCS environment.

## List connected NGFW devices

[only XSIAM]

> Returns a list of all Next-Generation Firewalls (NGFWs) currently connected to the Cloud Logging and Collection Service (CLCS) for the authenticated tenant.\
> \
> Each device in the response includes its serial number (\`device\_id\`), the CSP account ID it belongs to, and the region it is deployed in.\
> \
> \*\*Required license:\*\* This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security or Cloud Posture Security add-ons.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > View

[/only]

[only XDR]

> Returns a list of all Next-Generation Firewalls (NGFWs) currently connected to the Cloud Logging and Collection Service (CLCS) for the authenticated tenant.\
> \
> Each device in the response includes its serial number (\`device\_id\`), the CSP account ID it belongs to, and the region it is deployed in.\
> \
> \*\*Required license:\*\* This feature is included in XDR with the Cloud Runtime Security or Cloud Posture Security add-ons.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > View

[/only]

[only CLOUD]

> Returns a list of all Next-Generation Firewalls (NGFWs) currently connected to the Cloud Logging and Collection Service (CLCS) for the authenticated tenant.\
> \
> Each device in the response includes its serial number (\`device\_id\`), the CSP account ID it belongs to, and the region it is deployed in.\
> \
> \*\*Required license:\*\* This feature is included with Cortex Cloud Runtime Security or Cortex Cloud Posture Management.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > View

[/only]

Server: `https://api-yourfqdn`: Your Cortex tenant API endpoint. Replace `yourfqdn` with your tenant's fully qualified domain name.

Tag `CLCS Management`

**GET** `/public_api/v1/clcs/get_connected_devices` (getClcsConnectedDevices)
Headers: `Authorization` (string, required): Your Cortex API key.; `x-xdr-auth-id` (string, required): Your Cortex API key ID.; `x-xdr-nonce` (string): A unique nonce value used for request authentication.; `x-xdr-timestamp` (string): The Unix timestamp in milliseconds at the time the request is sent.
Responses:
- 200: A list of NGFW devices currently connected to CLCS.
  - `GetConnectedDevicesResponse`
- 401: Unauthorized. The API key or key ID is missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions to list connected devices. Ensure the key has Data Collection > Data Sources > View permission.
  - `ErrorResponse`
- 500: Internal server error. An unexpected error occurred on the server.
  - `ErrorResponse`

Schemas:
- `GetConnectedDevicesResponse` (object): The response envelope for the get connected devices operation.
  - The response envelope for the get connected devices operation.
  - `reply` (object, required): The response payload containing the list of connected devices.
    - `devices` (array of `ConnectedDevice`, required): A list of NGFW devices currently connected to CLCS. Returns an empty array if no devices are connected.
- `ErrorResponse` (object): A standard error response envelope returned when a request fails.
  - A standard error response envelope returned when a request fails.
  - `reply` (object, required): The error payload containing the status code, message, and additional detail.
    - `err_code` (integer, required): The HTTP status code of the error.
    - `err_extra` (string): Additional detail about the error, including remediation guidance where applicable.
    - `err_msg` (string, required): A short description of the error.
- `ConnectedDevice` (object): Represents a single NGFW device connected to CLCS.
  - Represents a single NGFW device connected to CLCS.
  - `csp_account_id` (integer, required): The CSP (Cloud Service Provider) account ID that the device belongs to.
  - `device_id` (string, required): The unique serial number of the NGFW device.
  - `region` (string, required): The cloud region where the device is deployed.

## Disconnect NGFW devices from CLCS

[only XSIAM]

> Disconnects one or more Next-Generation Firewalls (NGFWs) from the Cloud Logging and Collection Service (CLCS). This operation removes the specified devices from CLCS so they no longer forward logs to Cortex XDR.\
> \
> The request must specify the target devices by their serial numbers (\`device\_ids\`), along with the CSP account ID and region that the devices belong to. Up to 1000 device IDs can be submitted in a single request.\
> \
> If a device ID in the request does not exist or is not connected, it is silently ignored. The response returns only the IDs of devices that were successfully disconnected.\
> \
> \*\*Required license:\*\* This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security or Cloud Posture Security add-ons.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > Edit\
> \
> \*\*Validation rules:\*\*\
> \- \`device\_ids\`: Must contain 1–1000 unique alphanumeric strings, each 1–50 characters long.\
> \- \`csp\_account\_id\`: Must be a positive integer.\
> \- \`region\`: Must be a non-empty string (not whitespace-only, not a number).

[/only]

[only XDR]

> Disconnects one or more Next-Generation Firewalls (NGFWs) from the Cloud Logging and Collection Service (CLCS). This operation removes the specified devices from CLCS so they no longer forward logs to Cortex XDR.\
> \
> The request must specify the target devices by their serial numbers (\`device\_ids\`), along with the CSP account ID and region that the devices belong to. Up to 1000 device IDs can be submitted in a single request.\
> \
> If a device ID in the request does not exist or is not connected, it is silently ignored. The response returns only the IDs of devices that were successfully disconnected.\
> \
> \*\*Required license:\*\* This feature is included in XDR with the Cloud Runtime Security or Cloud Posture Security add-ons.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > Edit\
> \
> \*\*Validation rules:\*\*\
> \- \`device\_ids\`: Must contain 1–1000 unique alphanumeric strings, each 1–50 characters long.\
> \- \`csp\_account\_id\`: Must be a positive integer.\
> \- \`region\`: Must be a non-empty string (not whitespace-only, not a number).

[/only]

[only CLOUD]

> Disconnects one or more Next-Generation Firewalls (NGFWs) from the Cloud Logging and Collection Service (CLCS). This operation removes the specified devices from CLCS so they no longer forward logs to Cortex XDR.\
> \
> The request must specify the target devices by their serial numbers (\`device\_ids\`), along with the CSP account ID and region that the devices belong to. Up to 1000 device IDs can be submitted in a single request.\
> \
> If a device ID in the request does not exist or is not connected, it is silently ignored. The response returns only the IDs of devices that were successfully disconnected.\
> \
> \*\*Required license:\*\* This feature is included with Cortex Cloud Runtime Security or Cortex Cloud Posture Management.\
> \
> \*\*Required permission:\*\* Data Collection > Data Sources > Edit\
> \
> \*\*Validation rules:\*\*\
> \- \`device\_ids\`: Must contain 1–1000 unique alphanumeric strings, each 1–50 characters long.\
> \- \`csp\_account\_id\`: Must be a positive integer.\
> \- \`region\`: Must be a non-empty string (not whitespace-only, not a number).

[/only]

Server: `https://api-yourfqdn`: Your Cortex tenant API endpoint. Replace `yourfqdn` with your tenant's fully qualified domain name.

Tag `CLCS Management`

**POST** `/public_api/v1/clcs/disconnect_devices` (postClcsDisconnectDevices)
Headers: `Authorization` (string, required): Your Cortex API key.; `x-xdr-auth-id` (string, required): Your Cortex API key ID.; `x-xdr-nonce` (string): A unique nonce value used for request authentication.; `x-xdr-timestamp` (string): The Unix timestamp in milliseconds at the time the request is sent.
Request body (application/json, required): The list of NGFW devices to disconnect, identified by their serial numbers, CSP account ID, and region.:
- `DisconnectDevicesRequest`
Responses:
- 200: The operation completed. The response contains the IDs of devices that were successfully disconnected. Device IDs that were not found are silently omitted from the response.
  - `DisconnectDevicesResponse`
- 400: **Note:** This response describes the intended validation error envelope. The backend currently raises a generic `500 Internal Server Error` for these validation failures pending a fix to wrap Pydantic validation errors in the documented envelope. Treat the structure below as the contract clients should code against. Bad request. The request body failed validation. Common causes include duplicate device IDs, an invalid or zero-value `csp_account_id`, or an empty `region`.
  - `ErrorResponse`
- 401: Unauthorized. The API key or key ID provided for this request is missing or invalid.
  - `ErrorResponse`
- 403: Forbidden. The API key does not have the required permissions to disconnect devices. Ensure the key has Data Collection > Data Sources > Edit permission.
  - `ErrorResponse`
- 500: Internal server error. An unexpected error occurred while processing the disconnect request.
  - `ErrorResponse`

Schemas:
- `DisconnectDevicesRequest` (object): The request body for disconnecting NGFW devices from CLCS.
  - The request body for disconnecting NGFW devices from CLCS.
  - `request_data` (object, required): The parameters specifying which devices to disconnect.
    - `csp_account_id` (integer, required, minimum 1): The CSP (Cloud Service Provider) account ID that the devices belong to. Must be a positive integer.
    - `device_ids` (array of string, required, minItems 1, maxItems 1000, items minLength 1, items maxLength 50, items pattern `^[a-zA-Z0-9]+$`): A list of NGFW device serial numbers to disconnect. Must contain 1–1000 unique alphanumeric strings, each between 1 and 50 characters long. Items: An alphanumeric NGFW device serial number, between 1 and 50 characters.
    - `region` (string, required, minLength 1): The cloud region where the devices are deployed. Must be a non-empty string (not whitespace-only, not a numeric value).
- `DisconnectDevicesResponse` (object): The response envelope for the disconnect devices operation.
  - The response envelope for the disconnect devices operation.
  - `reply` (object, required): The response payload containing the IDs of successfully disconnected devices.
    - `device_ids` (array of string, required): The serial numbers of devices that were successfully disconnected. Device IDs from the request that were not found are silently omitted. Items: An alphanumeric NGFW device serial number.
- `ErrorResponse` (object): A standard error response envelope returned when a request fails.
  - A standard error response envelope returned when a request fails.
  - `reply` (object, required): The error payload containing the status code, message, and additional detail.
    - `err_code` (integer, required): The HTTP status code of the error.
    - `err_extra` (string): Additional detail about the error, including remediation guidance where applicable.
    - `err_msg` (string, required): A short description of the error.
