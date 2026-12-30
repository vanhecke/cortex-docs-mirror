# Syslog Servers

Path: Cortex XSIAM APIs > Cortex Platform > Syslog Servers
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/syslog-servers
Part: 2 of 3
## Create a syslog integration

> Create a new syslog integration.\
> \
> You must have **View/Edit Alert Notification** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/integrations/syslog/create":
    post:
      tags:
      - Syslog servers
      summary: Create a syslog integration
      description: |-
        Create a new syslog integration.

        You must have **View/Edit Alert Notification** permissions to run this endpoint.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-integrations-syslog-create
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    name:
                      type: string
                      description: Unique name for the syslog server integration.
                    address:
                      type: string
                      description: IP address or fully qualified domain name (FQDN) of the syslog server.
                    port:
                      type: integer
                      description: The port number on which the syslog server listens for messages.
                    protocol:
                      type: string
                      enum:
                      - TCP
                      - UDP
                      - TLS
                      description: |-
                        Select a method of communication:
                        - TCP: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail.
                        - UDP: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data.
                        - TLS:  Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
                    facility:
                      type: string
                      description: Choose one of the syslog standard values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
                    security_info:
                      type: object
                      description: The `security_info` parameters are necessary only when `protocol` is `TLS`.
                      properties:
                        certificate_name:
                          type: string
                          description: When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
                        ignore_cert_errors:
                          type: boolean
                          description: Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to `true`, logs will be forwarded even if the certificate contains errors.
                        certificate_content:
                          type: string
                          description: Binary string of the certificate.
                          format: binary
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  syslog_integration_id:
                    type: integer
                  name:
                    type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Get all or filtered syslog servers

> Get a complete or filtered list of syslog servers.\
> \
> You must have **View Alert Notification** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/integrations/syslog/get":
    post:
      tags:
      - Syslog servers
      summary: Get all or filtered syslog servers
      description: |-
        Get a complete or filtered list of syslog servers.

        You must have **View Alert Notification** permissions to run this endpoint.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-integrations-syslog-get
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields. An empty dictionary returns all results.
                  properties:
                    filters:
                      type: array
                      description: Array of filter fields. Each JSON object must contain a field, operator, and value.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - name
                            - id
                            - address
                            - status
                            description: |-
                              String that identifies the syslog server field the filter is matching. Filters are based on the following case-sensitive keywords:

                              - `name`
                              - `id`
                              - `address`
                              - `status`
                          operator:
                            type: string
                            enum:
                            - eq
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are:
                              - **eq** - used with `name`, `id`, `address`, and `status`
                          value:
                            type: string
                            description: |-
                              Value that the filter must match. The contents of this field will differ depending on the website field that you specified for this filter:

                              - name - string
              required:
              - request_data
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  objects_count:
                    type: integer
                    description: The number of syslog servers that are returned.
                  objects:
                    type: array
                    description: The syslog server details.
                    items:
                      type: object
                      properties:
                        SYSLOG_INTEGRATION_ID:
                          type: integer
                        SYSLOG_INTEGRATION_NAME:
                          type: string
                          description: Syslog server integration name.
                        SYSLOG_INTEGRATION_ADDRESS:
                          type: string
                          description: IP address or fully qualified domain name (FQDN) of the syslog server.
                        SYSLOG_INTEGRATION_PORT:
                          type: integer
                          description: The port number on which the syslog server listens for messages.
                        SYSLOG_INTEGRATION_PROTOCOL:
                          type: string
                          description: |-
                            The communication protocol:
                            - TCP: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail.
                            - UDP: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data.
                            - TLS:  Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
                        FACILITY:
                          type: string
                        SYSLOG_INTEGRATION_STATUS:
                          type: string
                        SYSLOG_INTEGRATION_ERROR:
                          type: string
                          nullable: true
                        SYSLOG_INTEGRATION_CERTIFICATE_NAME:
                          type: string
                          nullable: true
                        SYSLOG_INTEGRATION_IGNORE_CERTIFICATE_ERROR:
                          type: string
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

## Update a syslog integration

> Update the details of the specified syslog integration.\
> \
> You must have **View/Edit Alert Notification** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/integrations/syslog/update":
    post:
      tags:
      - Syslog servers
      summary: Update a syslog integration
      description: |-
        Update the details of the specified syslog integration.

        You must have **View/Edit Alert Notification** permissions to run this endpoint.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-integrations-syslog-update
      parameters:
      - name: Authorization
        in: header
        description: "{api_key}"
        required: true
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        description: "{api_key_id}"
        required: true
        schema:
          type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              required:
              - request_data
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  required:
                  - syslog_id
                  properties:
                    syslog_id:
                      type: string
                      description: ID of the syslog server
                    name:
                      type: string
                      description: Unique name for the syslog server integration.
                    address:
                      type: string
                      description: IP address or fully qualified domain name (FQDN) of the syslog server.
                    port:
                      type: string
                      description: The port number on which the syslog server listens for messages.
                    protocol:
                      type: string
                      enum:
                      - TCP
                      - UDP
                      - TLS
                      description: |-
                        Select a method of communication:
                        - `TCP`: No validation is made on the connection with the syslog server. However, if an error occurred with the domain used to make the connection, the Test connection will fail.
                        - `UDP`: No error checking, error correction, or acknowledgment. No validation is done for the connection or when sending data.
                        - `TLS`:  Cortex validates the syslog server certificate and uses the certificate signature and public key to encrypt the data sent over the connection.
                    facility:
                      type: string
                      description: Choose one of the syslog standard values. The value maps to how your syslog server uses the facility field to manage messages. For details on the facility field, see [RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424).
                    security_info:
                      type: object
                      description: The `security_info` parameters are relevant only when `protocol` is `TLS`.
                      properties:
                        certificate_name:
                          type: string
                          description: When using TLS for communication between Cortex and the syslog server, Cortex validates that the syslog receiver has a certificate. Specify the certificate name here.
                        ignore_cert_errors:
                          type: boolean
                          description: Whether to ignore certificate errors. For security reasons, this is not recommended. If you set this to `true`, logs will be forwarded even if the certificate contains errors.
                        certificate_content:
                          type: string
                          description: Binary string of the certificate.
                          format: binary
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: boolean
                    description: Whether the update was successful.
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Payment Required
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal Server Error
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```

