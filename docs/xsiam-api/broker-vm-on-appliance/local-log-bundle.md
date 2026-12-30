# Local log bundle

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Local log bundle
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/local-log-bundle
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/local-log-bundle
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/local-log-bundle
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://{broker_host}
API version: 1.0.0

Synchronous on-appliance log-bundle stream. Distinct from the tenant-side asynchronous flow under `broker-papi.yaml`'s `logs` tag — that one is request → poll → download against the cloud, this one is a single POST that streams the bundle back as `application/octet-stream`.

## Stream the on-appliance log bundle

> Collect and stream the on-appliance log bundle back to the caller\
> as `application/octet-stream` (a gzipped tar archive).\
> \
> The collector is **single-writer**: only one bundle generation\
> runs at a time. A concurrent call returns `503` with\
> `Retry-After: 60`.\
> \
> - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken).\
> - **DRF authenticates once** at request start; a token that\
>   expires mid-stream does NOT abort the response.\
> - **Response is streamed** — a downstream failure during\
>   collection (timeout, disk read error) surfaces as a truncated\
>   download, not as a clean `500`. Treat that case by inspecting\
>   the broker's request-level logs.

```yaml
security:
- PublicApiToken: []
components:
  securitySchemes:
    PublicApiToken:
      type: http
      scheme: bearer
      bearerFormat: opaque
      description: |
        Short-lived (10-minute TTL) opaque API token issued by
        [`generateToken`](#operation/generateToken). Sent as
        `Authorization: Bearer <token>`. A token that expires mid-request
        does NOT abort the response (DRF authenticates once at request
        start).
  responses:
    Unauthorized:
      description: Missing, malformed, or expired Bearer token.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
    InitialPasswordRequired:
      description: |
        `InitialPasswordGateMiddleware` blocked the request because the
        factory-default admin password has not yet been replaced via
        [`resetInitialPassword`](#operation/resetInitialPassword).
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PublicApiErrorResponse"
  schemas:
    PublicApiErrorResponse:
      type: object
      description: 'Canonical envelope for every error (`4xx`/`5xx`) JSON response.

        '
      required:
      - error
      properties:
        error:
          type: string
          description: |
            Human-readable error message. Pydantic validation failures
            are rendered as `"<field>: <message>; <field>: <message>; ..."`
            (semicolon-separated) by `format_pydantic_errors`.
        reply:
          nullable: true
          description: |
            Always `null` on error responses. Present in the envelope to
            keep the JSON shape consistent with success responses.
paths:
  "/public_api/v1/logs":
    post:
      tags:
      - logs
      operationId: issueLogBundle
      summary: Stream the on-appliance log bundle
      description: |
        Collect and stream the on-appliance log bundle back to the caller
        as `application/octet-stream` (a gzipped tar archive).

        The collector is **single-writer**: only one bundle generation
        runs at a time. A concurrent call returns `503` with
        `Retry-After: 60`.

        - **Authentication:** Bearer token from [`generateToken`](#operation/generateToken).
        - **DRF authenticates once** at request start; a token that
          expires mid-stream does NOT abort the response.
        - **Response is streamed** — a downstream failure during
          collection (timeout, disk read error) surfaces as a truncated
          download, not as a clean `500`. Treat that case by inspecting
          the broker's request-level logs.
      responses:
        '200':
          description: Gzipped tar archive of the on-appliance log bundle.
          headers:
            Content-Disposition:
              description: |
                Attachment filename of the form
                `broker_log_<device_id>_<timestamp>.tar.gz`, where
                `device_id` is the broker's `PLATFORM_ID` (or
                `unknown` if not yet registered) and `timestamp` is
                rendered as `%b_%d_%Y_%H_%M_%S` (e.g.
                `May_17_2026_10_30_00`).
              schema:
                type: string
          content:
            application/octet-stream:
              schema:
                type: string
                format: binary
                description: Raw bytes of the gzipped tar archive.
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/InitialPasswordRequired"
        '500':
          description: |
            Synchronous startup failure (e.g., Redis read error from
            `build_bundle_filename`, or pre-stream audit log emission
            failure). Streaming failures are NOT mapped to 500 — see
            the operation description.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
        '503':
          description: Another log collection is in progress; back off and retry.
          headers:
            Retry-After:
              description: Seconds to wait before retrying.
              schema:
                type: integer
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/PublicApiErrorResponse"
```
