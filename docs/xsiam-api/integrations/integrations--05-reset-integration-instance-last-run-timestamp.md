# Integrations

Path: Cortex XSIAM APIs > Integrations
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/integrations/integrations
Part: 5 of 5
## Reset integration instance last run timestamp

```yaml
paths:
  "/xsoar/public/v1/settings/integration/reset/{instance_id}":
    post:
      summary: Reset integration instance last run timestamp
      tags:
      - Integrations
      responses:
        '200':
          description: OK
      operationId: post-xsoar-public-v1-settings-integration-reset-instance_id
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: Reset the last run timestamp on the specified integration instance.
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties: {}
        description: Request payload.
```

## Delete credentials

> Delete the integration instance credentials specified by ID.\
> \
> For more information on integration instance credentials, see Manage credentials.

```yaml
paths:
  "/xsoar/public/v1/settings/credentials/delete":
    post:
      summary: Delete credentials
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties: {}
      operationId: post-xsoar-public-v1-settings-credentials-delete
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: |-
        Delete the integration instance credentials specified by ID.

        For more information on integration instance credentials, see [Manage credentials](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                id:
                  type: string
        description: Request payload.
      tags:
      - Integrations
```

## Get all credentials

> Get all integration instance credentials and their details.\
> \
> For more information on integration instance credentials, see Manage credentials.

```yaml
paths:
  "/xsoar/public/v1/settings/credentials":
    post:
      summary: Get all credentials
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  credentials:
                    type: array
                    items:
                      type: object
                      properties:
                        cacheVersn:
                          type: integer
                        hasCertificate:
                          type: boolean
                        hasCertificatePass:
                          type: boolean
                        hasPassword:
                          type: boolean
                        id:
                          type: string
                        locked:
                          type: boolean
                        modified:
                          type: string
                        name:
                          type: string
                        primaryTerm:
                          type: integer
                        sequenceNumber:
                          type: integer
                        sizeInBytes:
                          type: integer
                        user:
                          type: string
                        vaultInstanceId:
                          type: string
                        version:
                          type: integer
                        workgroup:
                          type: string
                  total:
                    type: integer
                    description: Total number of credentials returned.
      operationId: post-xsoar-public-v1-settings-credentials
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      description: |-
        Get all integration instance credentials and their details.

        For more information on integration instance credentials, see [Manage credentials](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                page:
                  type: integer
                size:
                  type: integer
                query:
                  type: string
        description: Request payload.
      tags:
      - Integrations
```

## Create or update credentials

> Create integration instance credentials or update existing credentials.\
> \
> **Create credentials**\
> \
> Omit `id` (or set it to an empty string or null) and set `version` to `0`. The credential ID is set to the value of `name`.\
> \
> **Update credentials**\
> \
> Send the credential object returned by the Get all credentials endpoint or by a previous create or update request, with your changes applied. Include `id`, `version`, `primaryTerm`, and `sequenceNumber`:\
> - The update succeeds only if `primaryTerm` and `sequenceNumber` match the stored credential. If the credential was changed since you retrieved it, the request fails with an `errOptimisticLock` error. Retrieve the credential again and resend the request.\
> - If you omit `primaryTerm` and `sequenceNumber`, or set `version` to `-1`, the stored credential is overwritten without a concurrency check.\
> - Secret values (`password`, `sshkey`, and `sshkeyPass`) are never returned in responses. To replace a secret, send the new value and set the matching flag (`hasPassword`, `hasCertificate`, or `hasCertificatePass`) to `true`. If the flag is `false` or omitted, the stored secret is kept and the value in the request is ignored.\
> \
> Field names are case-sensitive camelCase. Fields that aren't recognized, such as snake_case variants, are ignored.\
> \
> For more information on integration instance credentials, see Manage credentials.

```yaml
paths:
  "/xsoar/public/v1/settings/credentials":
    put:
      summary: Create or update credentials
      description: |-
        Create integration instance credentials or update existing credentials.

        **Create credentials**

        Omit `id` (or set it to an empty string or null) and set `version` to `0`. The credential ID is set to the value of `name`.

        **Update credentials**

        Send the credential object returned by the Get all credentials endpoint or by a previous create or update request, with your changes applied. Include `id`, `version`, `primaryTerm`, and `sequenceNumber`:
        - The update succeeds only if `primaryTerm` and `sequenceNumber` match the stored credential. If the credential was changed since you retrieved it, the request fails with an `errOptimisticLock` error. Retrieve the credential again and resend the request.
        - If you omit `primaryTerm` and `sequenceNumber`, or set `version` to `-1`, the stored credential is overwritten without a concurrency check.
        - Secret values (`password`, `sshkey`, and `sshkeyPass`) are never returned in responses. To replace a secret, send the new value and set the matching flag (`hasPassword`, `hasCertificate`, or `hasCertificatePass`) to `true`. If the flag is `false` or omitted, the stored secret is kept and the value in the request is ignored.

        Field names are case-sensitive camelCase. Fields that aren't recognized, such as snake_case variants, are ignored.

        For more information on integration instance credentials, see [Manage credentials](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/manage-credentials).
      operationId: put-xsoar-public-v1-settings-credentials
      parameters:
      - name: Authorization
        in: header
        required: true
        description: api_key
        schema:
          type: string
      - name: x-xdr-auth-id
        in: header
        required: true
        description: api_key_id
        schema:
          type: string
      requestBody:
        description: Credential details. To create credentials, omit `id` and set `version` to `0`. To update credentials, send the existing credential object with your changes, including `id`, `version`, `primaryTerm`, and `sequenceNumber`.
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
              - name
              properties:
                id:
                  type: string
                  nullable: true
                  description: Credential ID. Omit or leave empty when creating credentials. The ID is set to the value of `name`. Required when updating credentials.
                name:
                  type: string
                  description: Unique credential name. Can't contain parentheses. When creating credentials, this value is also used as the credential ID.
                user:
                  type: string
                  description: Username.
                password:
                  type: string
                  nullable: true
                  description: Password. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasPassword` is `true`.
                sshkey:
                  type: string
                  nullable: true
                  description: SSH private key or certificate. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasCertificate` is `true`.
                sshkeyPass:
                  type: string
                  nullable: true
                  description: Passphrase for the SSH key or certificate. Stored encrypted and never returned in responses. When updating credentials, this value is applied only if `hasCertificatePass` is `true`.
                workgroup:
                  type: string
                  nullable: true
                  description: Workgroup or domain.
                vaultInstanceId:
                  type: string
                  description: ID of the external credentials vault integration instance that the credentials are fetched from. Leave empty for credentials stored in Cortex XSIAM.
                hasPassword:
                  type: boolean
                  default: false
                  description: When updating credentials, set to `true` to replace the stored password with the value of `password`. If `false`, the stored password is kept.
                hasCertificate:
                  type: boolean
                  default: false
                  description: When updating credentials, set to `true` to replace the stored SSH key or certificate with the value of `sshkey`. If `false`, the stored value is kept.
                hasCertificatePass:
                  type: boolean
                  default: false
                  description: When updating credentials, set to `true` to replace the stored passphrase with the value of `sshkeyPass`. If `false`, the stored value is kept.
                version:
                  type: integer
                  format: int64
                  description: Set to `0` when creating credentials. When updating credentials, send the value returned for the credential. Set to `-1` to overwrite the stored credential without a concurrency check.
                primaryTerm:
                  type: integer
                  format: int64
                  description: Primary term of the stored credential revision. Used together with `sequenceNumber` to detect whether the credentials were changed since you retrieved them. When updating credentials, send the `primaryTerm` value returned for the credential. Omit when creating credentials.
                sequenceNumber:
                  type: integer
                  format: int64
                  description: Sequence number of the stored credential revision. Increases each time the credentials are saved. Used together with `primaryTerm` to detect whether the credentials were changed since you retrieved them. When updating credentials, send the `sequenceNumber` value returned for the credential. Omit when creating credentials.
                locked:
                  type: boolean
                  description: Read-only. Indicates whether the credentials were propagated from the main account in a multi-tenant deployment. The value in the request is ignored and the stored value is kept.
      responses:
        '200':
          description: The created or updated credentials. Secret values (`password`, `sshkey`, and `sshkeyPass`) aren't returned.
          content:
            application/json:
              schema:
                type: object
                properties:
                  cacheVersn:
                    type: integer
                    description: Internal cache version.
                  hasCertificate:
                    type: boolean
                    description: Whether an SSH key or certificate is stored.
                  hasCertificatePass:
                    type: boolean
                    description: Whether an SSH key passphrase is stored.
                  hasPassword:
                    type: boolean
                    description: Whether a password is stored.
                  id:
                    type: string
                    description: Credential ID.
                  locked:
                    type: boolean
                    description: Whether the credentials were propagated from the main account in a multi-tenant deployment and can be changed only from the main account.
                  modified:
                    type: string
                    description: Time the credentials were last modified, in ISO 8601 format.
                    format: date-time
                  name:
                    type: string
                    description: Credential name.
                  primaryTerm:
                    type: integer
                    description: Primary term of the stored credential revision. Used together with `sequenceNumber` for concurrency control. Include this value when you update the credentials. Omit when creating credentials.
                    format: int64
                  sequenceNumber:
                    type: integer
                    description: Sequence number of the stored credential revision. Increases each time the credentials are saved. Used together with `primaryTerm` for concurrency control. Include this value when you update the credentials. Omit when creating credentials.
                    format: int64
                  sizeInBytes:
                    type: integer
                    description: Size of the stored credential object, in bytes.
                  user:
                    type: string
                    description: Username.
                  vaultInstanceId:
                    type: string
                    description: ID of the external credentials vault integration instance. Empty for credentials stored in Cortex XSIAM.
                  version:
                    type: integer
                    description: Credential version. Incremented by 1 each time the credentials are updated.
                    format: int64
                  workgroup:
                    type: string
                    description: Workgroup or domain.
        '400':
          description: Bad request. Returned when the request body isn't valid JSON, the credential name already exists or contains parentheses, the credentials were changed since you retrieved them (`errOptimisticLock`), or the credentials couldn't be saved.
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    description: Error ID.
                  status:
                    type: integer
                    description: HTTP status code.
                  title:
                    type: string
                    description: Error title.
                  detail:
                    type: string
                    description: Error description.
                  error:
                    type: string
                    description: Underlying error message.
                  encrypted:
                    type: boolean
                  multires:
                    type: object
                    nullable: true
                    description: Per-tenant results when the request is propagated to child tenants in a multi-tenant deployment.
        '403':
          description: Forbidden. Returned when the API key is missing, invalid, or doesn't have permission to edit credentials, or when a child tenant tries to change locked credentials that were propagated from the main account.
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                    description: Error ID.
                  status:
                    type: integer
                    description: HTTP status code.
                  title:
                    type: string
                    description: Error title.
                  detail:
                    type: string
                    description: Error description.
                  error:
                    type: string
                    description: Underlying error message.
                  encrypted:
                    type: boolean
                  multires:
                    type: object
                    nullable: true
                    description: Per-tenant results when the request is propagated to child tenants in a multi-tenant deployment.
      tags:
      - Integrations
```
