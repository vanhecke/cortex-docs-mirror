# System Management

Path: Cortex XSIAM APIs > Cortex Platform > System Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/system-management
Part: 2 of 4
## System Health Check

> Perform a health check of your Cortex environment.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/healthcheck":
    get:
      tags:
      - System management
      summary: System Health Check
      description: |-
        Perform a health check of your Cortex environment.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: getHealthcheck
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
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    description: The condition of your Cortex environment.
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

## Get Tenant Info

> Get your tenant license information.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/system/get_tenant_info":
    post:
      tags:
      - System management
      summary: Get Tenant Info
      description: |-
        Get your tenant license information.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-system-get_tenant_info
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
                    description: List of available licenses, number of devices, and purchased add-ons on your tenant.
                    properties:
                      xsiam_premium_expiration:
                        type: integer
                      purchased_xsiam_premium:
                        type: object
                        properties:
                          users:
                            type: integer
                          gb:
                            type: integer
                          agents:
                            type: integer
                      pro_per_endpoint_expiration:
                        type: integer
                      purchased_pro_per_endpoint:
                        type: object
                        properties:
                          agents:
                            type: integer
                      data_enabled_pro_per_endpoint:
                        type: integer
                      prevent_expiration:
                        type: integer
                      purchased_prevent:
                        type: integer
                      installed_prevent:
                        type: integer
                      pro_gb_expiration:
                        type: integer
                      purchased_pro_gb:
                        type: object
                        properties:
                          gb:
                            type: integer
                      installed_pro_gb:
                        type: integer
                      compute_unit_expiration:
                        type: integer
                      purchased_compute_unit:
                        type: integer
                      host_insights_expiration:
                        type: integer
                      enabled_host_insights:
                        type: integer
                      purchased_host_insights:
                        type: integer
                      forensics_expiration:
                        type: integer
                      enabled_forensics:
                        type: integer
                      pro_cloud_expiration:
                        type: integer
                      purchased_pro_cloud:
                        type: object
                        properties:
                          agents:
                            type: integer
                      installed_pro_cloud:
                        type: integer
                      data_enabled_pro_cloud:
                        type: integer
                      identity_threat_expiration:
                        type: integer
                      xth_expiration:
                        type: integer
                      purchased_xth:
                        type: integer
                      threat_intelligence_management_expiration:
                        type: integer
                      purchased_threat_intelligence_management:
                        type: integer
                      attack_surface_management_expiration:
                        type: integer
                      purchased_attack_surface_management:
                        type: integer
                      xsiam_ep_hot_expiration:
                        type: string
                      purchased_xsiam_ep_hot:
                        type: integer
                      xsiam_ep_cold_expiration:
                        type: string
                      purchased_xsiam_ep_cold:
                        type: integer
                      xsiam_gb_hot_expiration:
                        type: string
                      purchased_xsiam_gb_hot:
                        type: integer
                      xsiam_gb_cold_expiration:
                        type: string
                      purchased_xsiam_gb_cold:
                        type: integer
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

## Get Users

> Retrieve a list of the current users in your environment.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/rbac/get_users":
    post:
      tags:
      - System management
      summary: Get Users
      description: |-
        Retrieve a list of the current users in your environment.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-rbac-get_users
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
                  description: Request data wrapper
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: array
                    description: JSON object containing the query result.
                    items:
                      type: object
                      properties:
                        user_email:
                          type: string
                          description: Email address of the user.
                        user_first_name:
                          type: string
                          description: First name of the user.
                        user_last_name:
                          type: string
                          description: Last name of the user.
                        role_name:
                          type: string
                          description: Role name associated with the user.
                        last_logged_in:
                          type: integer
                          nullable: true
                          description: Timestamp of when the user last logged in.
                        user_type:
                          type: string
                          description: Type of user.
                        groups:
                          type: array
                          description: Name of user groups associated with the user, if applicable.
                          items:
                            type: object
                        scope:
                          type: array
                          description: Name of scope associated with the user, if applicable.
                          items:
                            type: object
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

## Get Roles

> Retrieve information about one or more roles created in your environment.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/rbac/get_roles":
    post:
      tags:
      - System management
      summary: Get Roles
      description: |-
        Retrieve information about one or more roles created in your environment.

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-rbac-get_roles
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
                    role_names:
                      type: array
                      description: List of one or more role names in your environment for which you want detailed information.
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
                    type: array
                    description: JSON object containing the query result.
                    items:
                      type: object
                      properties:
                        pretty_name:
                          type: string
                          description: Name of the role as it appears in the Management Console.
                        permissions:
                          type: array
                          description: List of permissions associated with this role.
                          items:
                            type: string
                        insert_time:
                          type: integer
                          description: Timestamp of when the Role was created.
                        update_time:
                          type: integer
                          description: Timestamp of when the Role was last updated.
                        created_by:
                          type: string
                          description: Email of the user who created the Role.
                        description:
                          type: string
                          description: Description of the Role, if available.
                        groups:
                          type: array
                          description: Group names associated with the Role.
                          items:
                            type: string
                        users:
                          type: array
                          description: Email addresses of users associated with the Role.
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

