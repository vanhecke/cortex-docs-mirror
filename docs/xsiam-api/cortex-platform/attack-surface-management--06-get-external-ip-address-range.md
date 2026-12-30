# Attack Surface Management

Path: Cortex XSIAM APIs > Cortex Platform > Attack Surface Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/attack-surface-management
Part: 6 of 10
## Get External IP Address Range

> Get external IP address range details according to the range IDs. You can send up to 100 IDs.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_external_ip_address_range":
    post:
      summary: Get External IP Address Range
      description: |-
        Get external IP address range details according to the range IDs. You can send up to 100 IDs.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_external_ip_address_range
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
                  type: object
                  description: A dictionary containing the API request fields.
                  properties:
                    range_id_list:
                      type: array
                      description: A list of strings representing the range ID for which you want to get the details.
                      items:
                        type: string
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
                    properties:
                      details:
                        type: array
                        items:
                          type: object
                          properties:
                            range_id:
                              type: string
                            first_ip:
                              type: string
                            last_ip:
                              type: string
                            ips_count:
                              type: integer
                            active_responsive_ips_count:
                              type: integer
                            date_added:
                              type: integer
                            organization_handles:
                              type: array
                              items:
                                type: string
                            details:
                              type: object
                              properties:
                                networkRecords:
                                  type: array
                                  items:
                                    type: object
                                    properties:
                                      handle:
                                        type: string
                                      firstIp:
                                        type: string
                                      lastIp:
                                        type: string
                                      name:
                                        type: string
                                      whoIsServer:
                                        type: string
                                      lastChanged:
                                        type: integer
                                      organizationRecords:
                                        type: array
                                        items:
                                          type: object
                                          properties:
                                            handle:
                                              type: string
                                            dateAdded:
                                              type: integer
                                            address:
                                              type: string
                                            email:
                                              type: string
                                            phone:
                                              type: string
                                            org:
                                              type: string
                                            formattedName:
                                              type: string
                                            kind:
                                              type: string
                                            roles:
                                              type: array
                                              items:
                                                type: string
                                            lastChanged:
                                              type: integer
                                            firstRegistered:
                                              type: integer
                                            remarks:
                                              type: string
                                      remarks:
                                        type: string
                            explainers:
                              type: array
                              items:
                                type: object
                            ipaddress_version:
                              type: integer
                            business_units:
                              type: array
                              items:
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
      tags:
      - Attack surface management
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

## Get vulnerability tests

> Get a complete or filtered list of vulnerability tests. Results include details about each test, including the number of services confirmed vulnerable.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.

```yaml
paths:
  "/public_api/v1/assets/get_vulnerability_tests":
    post:
      summary: Get vulnerability tests
      description: |-
        Get a complete or filtered list of vulnerability tests. Results include details about each test, including the number of services confirmed vulnerable.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise Plus. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the ASM add-on.
      operationId: post-public_api-v1-assets-get_vulnerability_tests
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
        description: "\n\n"
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  properties:
                    filters:
                      type: array
                      description: An array of filter fields.
                      items:
                        type: object
                        properties:
                          field:
                            type: string
                            enum:
                            - name
                            - status
                            - vulnerability_ids
                            - description
                            - affected_software
                            - cwe_ids
                            - vendor_names
                            - severity_score
                            - epss_score
                            - count_vulnerable_services
                            description: Identifies the field the filter will match on.
                          operator:
                            type: string
                            description: "Identifies the comparison operator to use for this filter. The following list shows which operator can be used for each filter field:\r\n- `name`: contains, eq, neq\r\n- `status`: eq\r\n- `vulnerability_ids`: contains, not_contains\r\n- `description`: contains\r\n- `affected_software`: contains, not_contains\r\n- `cwe_ids`: contains, not_contains\r\n- `vendor_names`: contains, not_contains\r\n- `severity_score`: eq, neq, gte, lte\r\n- `epss_score`: eq, neq, gte, lte\r\n- `count_vulnerable_services`: eq, neq, gte, lte\r\n"
                          value:
                            type: string
                            description: "Value depends on the filter field used.\r\n- `name`: string e.g. apache\r\n- `status`: Enabled, Disabled\r\n- `vulnerability_ids`: strings in the form of CVE IDs, such as CVE-1, CVE-2\r\n- `description`: string e.g. apache\r\n- `affected_software`: strings\r\n- `cwe_ids`: strings in the form of CWE IDs such as CWE-20\r\n- `vendor_names`: strings such as Cisco, Siemens\r\n- `severity_score`: numbers, such as 2, 3.5\r\n- `epss_score`: numbers, such as 2, 3.5\r\n- `count_vulnerable_services`: integers, such as 1,2,5"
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
                    properties:
                      total_count:
                        type: integer
                      result_count:
                        type: integer
                      vulnerability_tests:
                        type: array
                        items:
                          type: object
                          properties:
                            id:
                              type: string
                            name:
                              type: string
                            vulnerability_ids:
                              type: array
                              items:
                                type: string
                            description:
                              type: string
                            status:
                              type: string
                            vendor_names:
                              type: array
                              items:
                                type: string
                            affected_software:
                              type: array
                              items:
                                type: object
                                properties:
                                  NAME:
                                    type: string
                                  VERSION_START_INCLUDING:
                                    type: integer
                                    nullable: true
                                  VERSION_START_EXCLUDING:
                                    type: integer
                                    nullable: true
                                  VERSION_END_INCLUDING:
                                    type: integer
                                    nullable: true
                                  VERSION_END_EXCLUDING:
                                    type: string
                                  VENDOR:
                                    type: string
                                  PRODUCT:
                                    type: string
                                  VERSION:
                                    type: string
                            severity_score:
                              type: number
                            cwe_ids:
                              type: array
                              items:
                                type: string
                            epss_score:
                              type: number
                            references:
                              type: array
                              items:
                                type: string
                            remediation_guidance:
                              type: string
                            first_published:
                              type: integer
                            created:
                              type: integer
                            count_vulnerable_services:
                              type: integer
                              nullable: true
      tags:
      - Attack surface management
```

## Bulk Update Vulnerability Tests

> Enable or disable vulnerability tests.\
> \
> To view vulnerability test results, use the Get All Services or Get Service Details endpoints.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on.

```yaml
paths:
  "/public_api/v1/assets/bulk_update_vulnerability_tests":
    post:
      tags:
      - Attack surface management
      summary: Bulk Update Vulnerability Tests
      description: |-
        Enable or disable vulnerability tests.

        To view vulnerability test results, use the [Get All Services](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public_api-v1-assets-get_external_services) or [Get Service Details](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/cortex-platform/attack-surface-management#post-public_api-v1-assets-get_external_service) endpoints.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on.
      operationId: post-public_api-v1-assets-bulk_update_vulnerability_tests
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
                    test_names:
                      type: array
                      description: "Names of tests, for example [\"test1\", \"test2\", \"test3\"]\r\n "
                      items:
                        type: string
                    status:
                      type: string
                      enum:
                      - Enabled
                      - Disabled
      responses:
        '200':
          description: OK
```

