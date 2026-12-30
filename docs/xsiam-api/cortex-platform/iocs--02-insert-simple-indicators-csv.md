# IOCs

Path: Cortex XSIAM APIs > Cortex Platform > IOCs
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/iocs
Part: 2 of 4
## Insert Simple Indicators, CSV

> Upload IOCs in CSV format that you retrieved from external threat intelligence sources. \
> \
> Note: Cortex XDR does not scan historic data, but rather only new incoming data.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/indicators/insert_csv":
    post:
      tags:
      - IOCs
      summary: Insert Simple Indicators, CSV
      description: "Upload IOCs in CSV format that you retrieved from external threat intelligence sources. \n\nNote: Cortex XDR does not scan historic data, but rather only new incoming data.\n\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: postInsertCsv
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
        description: ''
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: string
                  description: |-
                    The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is as string containing two or more comma-separated lines. The first line must contain the CSV header. All subsequent lines must represent IOC data. Each line must include at a minimum the required CSV fields, which are identified below. To help you validate the upload, you can send a separate validate field to view an array of errors with an unsuccessful call.

                    For the complete list of supported fields, see [Insert CSV Fields](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/cortex-platform-papi-tables#insert-csv-fields).
                validate:
                  type: boolean
                  description: Indicates whether to return an array of errors in the case of an unsuccessful update indicator API request.
              required:
              - request_data
      responses:
        '200':
          description: SUCCESS
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      success:
                        type: boolean
                        description: true=upload successful
                      validation_errors:
                        type: array
                        description: |-
                          Array of the following fields:
                          - indicator: Name of the indicator that failed to upload.
                          - error: Description of the error that caused the indicator to upload.
                        items:
                          type: object
                          properties:
                            indicator:
                              type: string
                            error:
                              type: string
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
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

## Insert Simple Indicators, JSON

> Upload IOCs as JSON objects that you retrieved from external threat intelligence sources.\
> \
> Note: Cortex XSIAM does not scan historic data, rather only new incoming data.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/indicators/insert_jsons":
    post:
      tags:
      - IOCs
      summary: Insert Simple Indicators, JSON
      description: |-
        Upload IOCs as JSON objects that you retrieved from external threat intelligence sources.

        Note: Cortex XSIAM does not scan historic data, rather only new incoming data.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: postInsertJsons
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
        description: |-
          The body of this request contains a JSON object with a single field: `request_data`. This field is required. Its value is an array of JSON objects, each element of which represents IOC data. Each object must include at a minimum the required fields, which are identified below.

          Note: Cortex XSIAM recommends you send the validate field in your request call to view the API validation errors. Without sending the validate field, the API may return a reply of 'true' without any information of why the IOC failed to upload.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: array
                  items:
                    type: object
                    properties:
                      indicator:
                        type: string
                        description: String that identifies the indicator you want to insert into Cortex XDR.
                      type:
                        type: string
                        enum:
                        - HASH
                        - IP
                        - DOMAIN_NAME
                        - FILENAME
                        description: The type of indicator.
                      severity:
                        type: string
                        enum:
                        - LOW
                        - MEDIUM
                        - HIGH
                        - CRITICAL
                        - INFO
                        description: The indicator's severity.
                      expiration_date:
                        type: integer
                        description: |-
                          Integer representing the indicator's expiration timestamp. This is a Unix epoch timestamp value, in milliseconds. If this indicator has no expiration, use `Never`. If this value is `NULL`, the indicator
                          receives the indicator's type value with the default expirationdate. Valid values are:
                          - 7 days
                          - 30 days
                          - 90 days
                          - 180 days
                      comment:
                        type: string
                        description: A descriptive comment.
                      reputation:
                        type: string
                        enum:
                        - GOOD
                        - BAD
                        - SUSPICIOUS
                        - UNKNOWN
                        - NO_REPUTATION
                        description: Keyword representing the indicator's reputation.
                      reliability:
                        type: string
                        enum:
                        - A
                        - B
                        - C
                        - D
                        - E
                        - F
                        - G
                        description: Character representing the indicator's reliability rating. Valid values are A - F. A is the most reliable, F is the least.
                      vendors:
                        type: array
                        description: A list of vendors including vendor name, reliability, and reputation.
                        items:
                          type: object
                          properties:
                            vendor_name:
                              type: string
                              description: Vendor name.
                            reliability:
                              type: string
                              description: Vendor reliability.
                            reputation:
                              type: string
                              description: Vendor reputation.
                      class:
                        type: string
                    required:
                    - indicator
                    - type
                    - severity
                validate:
                  type: boolean
                  description: Whether to return an array of errors in the case of an unsuccessful update indicator API request.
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
                  reply:
                    type: object
                    description: JSON object containing a query result.
                    properties:
                      success:
                        type: boolean
                        description: Indicates if any of the IOCs were upload successfully.
                      validation_errors:
                        type: array
                        description: Array of the IOCs that did not upload.
                        items:
                          type: object
                          properties:
                            indicator:
                              type: string
                              description: Name of the indicator that failed to upload.
                            error:
                              type: string
                              description: Description of the error that caused the indicator to fail upload.
        '400':
          description: Bad Request. Got an invalid JSON.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '402':
          description: Unauthorized access. User does not have the required license type to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/reply"
        '500':
          description: Internal server error. A unified status for API communication type errors.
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

