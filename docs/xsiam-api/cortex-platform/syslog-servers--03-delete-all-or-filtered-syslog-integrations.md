# Syslog Servers

Path: Cortex XSIAM APIs > Cortex Platform > Syslog Servers
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/syslog-servers
Part: 3 of 3
## Delete all or filtered syslog integrations

> Delete all the syslog integrations or the ones who match the filter criteria.\
> \
> You must have **View/Edit Alert Notification** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/integrations/syslog/delete":
    post:
      tags:
      - Syslog servers
      summary: Delete all or filtered syslog integrations
      description: |-
        Delete all the syslog integrations or the ones who match the filter criteria.

        You must have **View/Edit Alert Notification** permissions to run this endpoint.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-integrations-syslog-delete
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
                  description: A dictionary containing the API request fields. An empty dictionary deletes all syslog servers.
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
                            description: |-
                              String that identifies the syslog server field the filter is matching. Filters are based on the following case-sensitive keywords:

                              - `name`
                          operator:
                            type: string
                            enum:
                            - eq
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid operator keywords and corresponding filter fields are:
                              - **eq** - used with `name`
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

## Test syslog integration

> Tests a syslog integration's validity.\
> \
> You must have **View Alert Notification** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/integrations/syslog/test":
    post:
      tags:
      - Syslog servers
      summary: Test syslog integration
      description: |-
        Tests a syslog integration's validity.

        You must have **View Alert Notification** permissions to run this endpoint.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-integrations-syslog-test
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
                  description: A dictionary containing the API request fields.
                  properties:
                    syslog_id:
                      type: string
                      description: If you include the `syslog_id` of an existing syslog integration, it will try to load the certificate data from the database to test the existing syslog integration.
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
              required:
              - request_data
      responses:
        '200':
          description: OK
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
