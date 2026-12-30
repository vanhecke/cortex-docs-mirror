# Cortex CLI

Path: Cortex Cloud APIs > Cortex Platform > Cortex CLI
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/cortex-cli
Server: https://api-yourfqdn
API version: Cortex Cloud 2.3
APIs for managing the Cortex CLI

## Get the latest version of the Cortex CLI.

> Get the latest version of Cortex CLI.\
> \
> **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

```yaml
paths:
  "/public_api/v1/cli/releases/version":
    get:
      operationId: GetPublicCLIVersion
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
      tags:
      - Cortex CLI
      summary: Get the latest version of the Cortex CLI.
      description: |-
        Get the latest version of Cortex CLI.

        **Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management.
      responses:
        '200':
          description: Success
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/VersionObj"
        '400':
          description: Bad Request. Invalid Input.
        '401':
          description: Unauthorized access. User does not have the required license type to run this API.
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
        '500':
          description: Service had unexpected internal error
components:
  schemas:
    VersionObj:
      title: VersionObj
      type: object
      required:
      - version
      properties:
        version:
          type: string
          description: Cortex CLI version
```
