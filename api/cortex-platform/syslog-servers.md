# Syslog Servers
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/syslog-servers, xdr-api/cortex-platform/syslog-servers, cortex-cloud-api/cortex-platform/syslog-servers, agentix-api/cortex-agentix/syslog-servers

APIs for managing syslog servers

## Create a syslog integration

[only XSIAM]

> Create a new syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Create a new syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Create a new syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Create a new syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Syslog servers`

**POST** `/public_api/v1/integrations/syslog/create` (post-public_api-v1-integrations-syslog-create)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `address` (string): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string): Choose one of the syslog standard values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `name` (string): Unique name for the syslog server integration.
  - `port` (integer): The port number on which the syslog server listens for messages.
  - `protocol` (string, enum: TCP, UDP, TLS): Select a method of communication: - TCP: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail. - UDP: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data. - TLS: Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
  - `security_info` (object): The `security_info` parameters are necessary only when `protocol` is `TLS`.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to `true`, logs will be forwarded even if the certificate contains errors.
Responses:
- 200: OK
  - `name` (string)
  - `syslog_integration_id` (integer)
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Get all or filtered syslog servers

[only XSIAM]

> Get a complete or filtered list of syslog servers.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Get a complete or filtered list of syslog servers.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get a complete or filtered list of syslog servers.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Get a complete or filtered list of syslog servers.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Syslog servers`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/integrations/syslog/get` (post-public_api-v1-integrations-syslog-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields. Each JSON object must contain a field, operator, and value.
    - `field` (string, enum: name, id, address, status): String that identifies the syslog server field the filter is matching. Filters are based on the following case-sensitive keywords: - `name` - `id` - `address` - `status`
    - `operator` (string, enum: eq): String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are: - **eq** - used with `name`, `id`, `address`, and `status`
    - `value` (string): Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter: - name - string
Responses:
- 200: OK
  - `objects` (array of object): The syslog server details.
    - `FACILITY` (string)
    - `SYSLOG_INTEGRATION_ADDRESS` (string): IP address or fully qualified domain name (FQDN) of the syslog server.
    - `SYSLOG_INTEGRATION_CERTIFICATE_NAME` (string)
    - `SYSLOG_INTEGRATION_ERROR` (string)
    - `SYSLOG_INTEGRATION_ID` (integer)
    - `SYSLOG_INTEGRATION_IGNORE_CERTIFICATE_ERROR` (string)
    - `SYSLOG_INTEGRATION_NAME` (string): Syslog server integration name.
    - `SYSLOG_INTEGRATION_PORT` (integer): The port number on which the syslog server listens for messages.
    - `SYSLOG_INTEGRATION_PROTOCOL` (string): The communication protocol: - TCP: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail. - UDP: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data. - TLS: Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
    - `SYSLOG_INTEGRATION_STATUS` (string)
  - `objects_count` (integer): The number of syslog servers that are returned.
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/integrations/syslog/get` (post-public_api-v1-integrations-syslog-get)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields. An empty dictionary returns all results.
  - `filters` (array of object): Array of filter fields. Each JSON object must contain a field, operator, and value.
    - `field` (string, enum: name, id, address, status): String that identifies the syslog server field the filter is matching. Filters are based on the following case-sensitive keywords: - `name` - `id` - `address` - `status`
    - `operator` (string, enum: eq): String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are: - **eq** - used with `name`, `id`, `address`, and `status`
    - `value` (string): Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter: - name - string
Responses:
- 200: OK
  - `objects` (array of object): The syslog server details.
    - `FACILITY` (string)
    - `SYSLOG_INTEGRATION_ADDRESS` (string): IP address or fully qualified domain name (FQDN) of the syslog server.
    - `SYSLOG_INTEGRATION_CERTIFICATE_NAME` ()
    - `SYSLOG_INTEGRATION_ERROR` ()
    - `SYSLOG_INTEGRATION_ID` (integer)
    - `SYSLOG_INTEGRATION_IGNORE_CERTIFICATE_ERROR` (string)
    - `SYSLOG_INTEGRATION_NAME` (string): Syslog server integration name.
    - `SYSLOG_INTEGRATION_PORT` (integer): The port number on which the syslog server listens for messages.
    - `SYSLOG_INTEGRATION_PROTOCOL` (string): The communication protocol: - TCP: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail. - UDP: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data. - TLS: Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
    - `SYSLOG_INTEGRATION_STATUS` (string)
  - `objects_count` (integer): The number of syslog servers that are returned.
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[/only]

[shared B0008]

## Update a syslog integration

[only XSIAM]

> Update the details of the specified syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Update the details of the specified syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Update the details of the specified syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Update the details of the specified syslog integration.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Syslog servers`

**POST** `/public_api/v1/integrations/syslog/update` (post-public_api-v1-integrations-syslog-update)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `address` (string): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string): Choose one of the syslog standard values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `name` (string): Unique name for the syslog server integration.
  - `port` (string): The port number on which the syslog server listens for messages.
  - `protocol` (string, enum: TCP, UDP, TLS): Select a method of communication: - `TCP`: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail. - `UDP`: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data. - `TLS`: Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
  - `security_info` (object): The `security_info` parameters are relevant only when `protocol` is `TLS`.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to `true`, logs will be forwarded even if the certificate contains errors.
  - `syslog_id` (string, required): ID of the syslog server
Responses:
- 200: OK
  - `reply` (boolean): Whether the update was successful.
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Delete all or filtered syslog integrations

[only XSIAM]

> Delete all the syslog integrations or the ones who match the filter criteria.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Delete all the syslog integrations or the ones who match the filter criteria.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Delete all the syslog integrations or the ones who match the filter criteria.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Delete all the syslog integrations or the ones who match the filter criteria.\
> \
> You must have \*\*View/Edit Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Syslog servers`

**POST** `/public_api/v1/integrations/syslog/delete` (post-public_api-v1-integrations-syslog-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields. An empty dictionary deletes all syslog servers.
  - `filters` (array of object): Array of filter fields. Each JSON object must contain a field, operator, and value.
    - `field` (string, enum: name): String that identifies the syslog server field the filter is matching. Filters are based on the following case-sensitive keywords: - `name`
    - `operator` (string, enum: eq): String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are: - **eq** - used with `name`
    - `value` (string): Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter: - name - string
Responses:
- 200: OK
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]

## Test syslog integration

[only XSIAM]

> Tests a syslog integration's validity.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Tests a syslog integration's validity.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Tests a syslog integration's validity.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Tests a syslog integration's validity.\
> \
> You must have \*\*View Alert Notification\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Syslog servers`

**POST** `/public_api/v1/integrations/syslog/test` (post-public_api-v1-integrations-syslog-test)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required): A dictionary containing the API request fields.
  - `address` (string): IP address or fully qualified domain name (FQDN) of the syslog server.
  - `facility` (string): Choose one of the syslog standard values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
  - `name` (string): Unique name for the syslog server integration.
  - `port` (string): The port number on which the syslog server listens for messages.
  - `protocol` (string, enum: TCP, UDP, TLS): Select a method of communication: - `TCP`: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail. - `UDP`: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data. - `TLS`: Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
  - `security_info` (object): The `security_info` parameters are relevant only when `protocol` is `TLS`.
    - `certificate_content` (string binary): Binary string of the certificate.
    - `certificate_name` (string): When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
    - `ignore_cert_errors` (boolean): Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to `true`, logs will be forwarded even if the certificate contains errors.
  - `syslog_id` (string): If you include the `syslog_id` of an existing syslog integration, it will try to load the certificate data from the database to test the existing syslog integration.
Responses:
- 200: OK
- 400: Bad Request
  - `reply`
- 401: Unauthorized
  - `reply`
- 402: Payment Required
  - `reply`
- 403: Forbidden
  - `reply`
- 500: Internal Server Error
  - `reply`

[shared B0008]
