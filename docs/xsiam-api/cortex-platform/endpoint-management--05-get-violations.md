# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 5 of 19
## Get Violations

> Gets a list of device control violations filtered by selected fields. You can retrieve up to 100 violations.\
> \
> When filtering by multiple fields:\
> - Response is concatenated using AND condition (OR is not supported).\
> - Maximum result set size is 100.\
> - Offset is the zero-based number of cases from the start of the result set.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/device_control/get_violations":
    post:
      tags:
      - Endpoint Management
      summary: Get Violations
      description: |-
        Gets a list of device control violations filtered by selected fields. You can retrieve up to 100 violations.

        When filtering by multiple fields:
        - Response is concatenated using AND condition (OR is not supported).
        - Maximum result set size is 100.
        - Offset is the zero-based number of cases from the start of the result set.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postGetViolations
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
        description: You can send a request to retrieve either *all* or *filtered* results.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: An empty object returns all results.
                  properties:
                    filters:
                      type: array
                      description: Provides an array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - endpoint_id_list
                            - type
                            - timestamp
                            - ip_list
                            - vendor
                            - vendor_id
                            - product
                            - product_id
                            - serial
                            - hostname
                            - violation_id_list
                            - username
                            description: |-
                              String that identifies the violation field the filter is matching. Filters are based on the following keywords:
                              - `endpoint_id_list`: List of endpoint IDs.
                              - `type`: Type of violation.
                              - `timestamp`: Timestamp of the violation.
                              - `ip_list`: List of IP addresses.
                              - `vendor`: Name of vendor.
                              - `vendor_id`: Vendor ID.
                              - `product`: Name of product.
                              - `product_id`: Product ID.
                              - `serial`: Serial number.
                              - `hostname`: Hostname.
                              - `violation_id_list`: List of violation IDs.
                              - `username`: Username.
                          operator:
                            type: string
                            enum:
                            - in
                            - gte
                            - lte
                            description: |-
                              String that identifies the comparison operator you want to use for this filter. Valid keywords are:
                              `in`
                              — Permitted for all fields except `timestamp`.
                              `gte` / `lte`
                              — Permitted only for `timestamp`.
                          value:
                            description: |-
                              Value that this filter must match. The contents of this field will differ depending on the violation field that you specified for this filter:
                              - `timestamp`: Integer, in UTC timezone epoch milliseconds
                              - `violation_id_list`: List of integers
                              - `ip_list`: Must contain an IP string
                              - `type`: Must be either `cd-rom`, `disk drive`, `floppy disk`, `portable device`
                              - All other fields need to be list of strings.
                            oneOf:
                            - type: array
                              items:
                                oneOf:
                                - type: integer
                                - type: string
                            - type: integer
                            - type: string
                        required:
                        - field
                        - operator
                        - value
                    search_from:
                      type: integer
                      description: |-
                        Integer representing the starting offset within the query result set from which you want violations returned.
                        Violations are returned as a zero-based list. Any violation indexed less than this value is not returned in the final result set and defaults to zero.
                    search_to:
                      type: integer
                      description: |-
                        An integer representing the end of offset within the result set after which you do not want violations returned.
                        Violations in the violation list that are indexed higher than this value are not returned in the final results set. Defaults to zero, which returns all alerts to the end of the list.
                    sort:
                      type: object
                      description: Identifies the sort order for the result set.
                      properties:
                        field:
                          type: string
                          enum:
                          - endpoint_id_list
                          - type
                          - timestamp
                          - ip_list
                          - vendor
                          - vendor_id
                          - product
                          - product_id
                          - serial
                          - hostname
                          - violation_id_list
                          - username
                          description: The field you want to sort by.
                        value:
                          type: string
                          enum:
                          - asc
                          - desc
                          description: Can be either `asc` (ascending) or `desc` (descending).
                          default: desc
                      required:
                      - field
                      - value
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      total_count:
                        type: integer
                        description: Number of total results of this filter without paging.
                      result_count:
                        type: integer
                        description: Number of alerts actually returned as a result.
                      violations:
                        type: array
                        items:
                          "$ref": "#/components/schemas/violation"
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
    violation:
      type: object
      title: violation
      properties:
        hostname:
          type: string
        username:
          type: string
        ip:
          type: string
        timestamp:
          type: integer
        violation_id:
          type: integer
        type:
          type: string
        vendor_id:
          type: string
        vendor:
          type: string
        product_id:
          type: string
        product:
          type: string
        serial:
          type: string
        endpoint_id:
          type: string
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

## Get Distribution status

> Check the status of the installation package.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/distributions/get_status":
    post:
      tags:
      - Endpoint Management
      summary: Get Distribution status
      description: |-
        Check the status of the installation package.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postGetStatus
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
                  properties:
                    distribution_id:
                      type: string
                      description: The installation package ID.
                  required:
                  - distribution_id
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      status:
                        type: string
                        description: The status of the installation package.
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

## Get Distribution URL

> Get the distribution URL for downloading the installation package.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/distributions/get_dist_url":
    post:
      tags:
      - Endpoint Management
      summary: Get Distribution URL
      description: |-
        Get the distribution URL for downloading the installation package.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postGetDistUrl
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
                  properties:
                    distribution_id:
                      type: string
                      description: Installation package ID.
                    package_type:
                      type: string
                      description: |-
                        A string representing the type of installation package. Select *one* of the following valid keywords and values:
                        - `upgrade`
                        Package type should match the distribution type or platform:
                        - `sh`: x86_64 Linux SH installer
                        - `rpm`: x86_64 Linux RPM installer
                        - `deb`: x86_64 Linux DEB installer
                        - `aarch64_sh`: aarch64 Linux SH installer
                        - `aarch64_rpm`: aarch64 Linux RPM installer
                        - `aarch64_deb`: aarch64 Linux DEB installer
                        - `pkg`: Mac
                        - `x86`: Windows
                        - `x64`: Windows
                        - `arm`: Windows ARM64
                  required:
                  - distribution_id
                  - package_type
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      distribution_url:
                        type: string
                        description: URL for downloading the installation package.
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

