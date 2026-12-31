# Cortex CLI
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cortex-platform/cortex-cli, xdr-api/cortex-platform/cortex-cli, cortex-cloud-api/cortex-platform/cortex-cli

APIs for managing the Cortex CLI

## Get the latest version of the Cortex CLI.

[only XSIAM]

> Get the latest version for Cortex CLI.

[/only]

[only XDR]

> Get the latest version of Cortex CLI. \
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get the latest version of Cortex CLI.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

Server: `https://api-yourfqdn`

Tag `Cortex CLI`

**GET** `/public_api/v1/cli/releases/version` (GetPublicCLIVersion)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Success
  - `VersionObj`
- 400: Bad Request. Invalid Input.
- 401: Unauthorized access. User does not have the required license type to run this API.
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
- 500: Service had unexpected internal error

Schemas:
- `VersionObj` (object)
  - `version` (string, required): Cortex CLI version
