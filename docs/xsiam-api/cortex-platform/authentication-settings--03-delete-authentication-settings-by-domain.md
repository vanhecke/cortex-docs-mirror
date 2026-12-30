# Authentication Settings

Path: Cortex XSIAM APIs > Cortex Platform > Authentication Settings
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/authentication-settings
Part: 3 of 3
## Delete authentication settings by domain

> Delete all authentication settings for the specified domain. \
> \
> **Note: ** The first configuration on the tenant is the default configuration and cannot be deleted.\
> \
> You must have **Instance Administrator** permissions to run this endpoint.\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/authentication-settings/delete":
    post:
      tags:
      - Authentication settings
      summary: Delete authentication settings by domain
      description: "Delete all authentication settings for the specified domain. \n\n**Note: ** The first configuration on the tenant is the default configuration and cannot be deleted.\n\nYou must have **Instance Administrator** permissions to run this endpoint.\n\nRequired license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**"
      operationId: post-public_api-v1-authentication-settings-delete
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
                    domain:
                      type: string
                      description: The domain whose authentication settings you want to delete.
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

## Get authentication settings for all configured domains

> Get all the authentication settings for every configured domain in the tenant.\
> \
> **RBAC permissions:** Configurations > Access Management > View\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/authentication-settings/get/settings":
    post:
      tags:
      - Authentication settings
      summary: Get authentication settings for all configured domains
      description: |
        Get all the authentication settings for every configured domain in the tenant.

        **RBAC permissions:** Configurations > Access Management > View

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-authentication-settings-get-settings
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
                    type: array
                    items:
                      type: object
                      properties:
                        tenant_id:
                          type: string
                        name:
                          type: string
                        domain:
                          type: string
                        idp_enabled:
                          type: boolean
                        default_role:
                          type: string
                          nullable: true
                        is_account_role:
                          type: string
                          nullable: true
                        idp_certificate:
                          type: string
                        idp_issuer:
                          type: string
                        idp_sso_url:
                          type: string
                        metadata_url:
                          type: string
                        mappings:
                          type: object
                          properties:
                            email:
                              type: string
                            firstname:
                              type: string
                            group_name:
                              type: string
                            lastname:
                              type: string
                        advanced_settings:
                          type: object
                          properties:
                            authn_context_enabled:
                              type: boolean
                            force_authn:
                              type: object
                              nullable: true
                            idp_single_logout_url:
                              type: string
                            relay_state:
                              type: string
                            service_provider_private_key:
                              type: string
                            service_provider_public_cert:
                              type: string
                        sp_entity_id:
                          type: string
                        sp_logout_url:
                          type: string
                        sp_url:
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

## Get IdP metadata

> Get the metadata for all IdPs.\
> \
> **RBAC permissions:** Configurations > Access Management > View\
> \
> Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**

```yaml
paths:
  "/public_api/v1/authentication-settings/get/metadata":
    post:
      tags:
      - Authentication settings
      summary: Get IdP metadata
      description: |-
        Get the metadata for all IdPs.

        **RBAC permissions:** Configurations > Access Management > View

        Required license: **Cortex XSIAM Premium** or **Cortex XSIAM Enterprise** or **Cortex XSIAM NG SIEM**
      operationId: post-public_api-v1-authentication-settings-get-metadata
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
                    properties:
                      sp_entity_id:
                        type: string
                      sp_logout_url:
                        type: string
                      sp_url:
                        type: string
                      tenant_id:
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
