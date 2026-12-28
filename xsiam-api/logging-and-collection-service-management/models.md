# Models

## The GetConnectedDevicesResponse object

```json
{"openapi":"3.0.1","info":{"title":"Cortex XSIAM Cloud Logging and Collection Service Management APIs","version":"1.0.0"},"components":{"schemas":{"GetConnectedDevicesResponse":{"type":"object","description":"The response envelope for the get connected devices operation.","properties":{"reply":{"type":"object","description":"The response payload containing the list of connected devices.","properties":{"devices":{"type":"array","description":"A list of NGFW devices currently connected to CLCS. Returns an empty array if no devices are connected.","items":{"$ref":"#/components/schemas/ConnectedDevice"}}},"required":["devices"]}},"required":["reply"]},"ConnectedDevice":{"type":"object","description":"Represents a single NGFW device connected to CLCS.","properties":{"device_id":{"type":"string","description":"The unique serial number of the NGFW device."},"csp_account_id":{"type":"integer","description":"The CSP (Cloud Service Provider) account ID that the device belongs to."},"region":{"type":"string","description":"The cloud region where the device is deployed."}},"required":["device_id","csp_account_id","region"]}}}}
```

## The ConnectedDevice object

```json
{"openapi":"3.0.1","info":{"title":"Cortex XSIAM Cloud Logging and Collection Service Management APIs","version":"1.0.0"},"components":{"schemas":{"ConnectedDevice":{"type":"object","description":"Represents a single NGFW device connected to CLCS.","properties":{"device_id":{"type":"string","description":"The unique serial number of the NGFW device."},"csp_account_id":{"type":"integer","description":"The CSP (Cloud Service Provider) account ID that the device belongs to."},"region":{"type":"string","description":"The cloud region where the device is deployed."}},"required":["device_id","csp_account_id","region"]}}}}
```

## The DisconnectDevicesRequest object

```json
{"openapi":"3.0.1","info":{"title":"Cortex XSIAM Cloud Logging and Collection Service Management APIs","version":"1.0.0"},"components":{"schemas":{"DisconnectDevicesRequest":{"type":"object","description":"The request body for disconnecting NGFW devices from CLCS.","properties":{"request_data":{"type":"object","description":"The parameters specifying which devices to disconnect.","properties":{"device_ids":{"type":"array","description":"A list of NGFW device serial numbers to disconnect. Must contain 1–1000 unique alphanumeric strings, each between 1 and 50 characters long.","minItems":1,"maxItems":1000,"items":{"type":"string","description":"An alphanumeric NGFW device serial number, between 1 and 50 characters.","minLength":1,"maxLength":50,"pattern":"^[a-zA-Z0-9]+$"}},"csp_account_id":{"type":"integer","description":"The CSP (Cloud Service Provider) account ID that the devices belong to. Must be a positive integer.","minimum":1},"region":{"type":"string","description":"The cloud region where the devices are deployed. Must be a non-empty string (not whitespace-only, not a numeric value).","minLength":1}},"required":["device_ids","csp_account_id","region"]}},"required":["request_data"]}}}}
```

## The DisconnectDevicesResponse object

```json
{"openapi":"3.0.1","info":{"title":"Cortex XSIAM Cloud Logging and Collection Service Management APIs","version":"1.0.0"},"components":{"schemas":{"DisconnectDevicesResponse":{"type":"object","description":"The response envelope for the disconnect devices operation.","properties":{"reply":{"type":"object","description":"The response payload containing the IDs of successfully disconnected devices.","properties":{"device_ids":{"type":"array","description":"The serial numbers of devices that were successfully disconnected. Device IDs from the request that were not found are silently omitted.","items":{"type":"string","description":"An alphanumeric NGFW device serial number."}}},"required":["device_ids"]}},"required":["reply"]}}}}
```

## The ErrorResponse object

```json
{"openapi":"3.0.1","info":{"title":"Cortex XSIAM Cloud Logging and Collection Service Management APIs","version":"1.0.0"},"components":{"schemas":{"ErrorResponse":{"type":"object","description":"A standard error response envelope returned when a request fails.","properties":{"reply":{"type":"object","description":"The error payload containing the status code, message, and additional detail.","properties":{"err_code":{"type":"integer","description":"The HTTP status code of the error."},"err_msg":{"type":"string","description":"A short description of the error."},"err_extra":{"type":"string","description":"Additional detail about the error, including remediation guidance where applicable."}},"required":["err_code","err_msg"]}},"required":["reply"]}}}}
```
