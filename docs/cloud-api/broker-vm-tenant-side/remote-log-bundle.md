# Remote log bundle

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Remote log bundle
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/remote-log-bundle
Server: https://api-{fqdn}
API version: 1.0.0
Cloud-orchestrated three-step flow to obtain a log bundle from a remote broker: request generation, poll for completion, then download. For an on-appliance synchronous stream, use the `/public_api/v1/logs` endpoint of the direct Broker API spec.

## Request asynchronous log-bundle collection from a broker

> Ask the broker to collect a log bundle and upload it to cloud\
> storage. The operation is **idempotent**: if a previous bundle\
> request for the same broker is still in flight, this call returns\
> `LogRequestAlreadyInProgress` rather than enqueuing a second job.\
> \
> Once enqueued, poll\
> [`getLogBundleStatus`](#operation/getLogBundleStatus) until\
> `LogRequestSucceeded`, then download via\
> [`downloadLogBundle`](#operation/downloadLogBundle).\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  parameters:
    DeviceIdPath:
      name: device_id
      in: path
      required: true
      description: The broker device identifier as returned by `getBrokers`.
      schema:
        type: string
        minLength: 1
  schemas:
    LogBundleGenerateResponse:
      description: 'Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).

        '
      type: object
      required:
      - code
      - status
      properties:
        code:
          type: string
          enum:
          - LogRequestSubmitted
          - LogRequestAlreadyInProgress
          description: |
            `LogRequestSubmitted` — a new bundle request was enqueued.
            `LogRequestAlreadyInProgress` — a prior request is still in
            flight and was not duplicated.
        status:
          type: boolean
          description: Always `true` for this endpoint; reserved for parity with the legacy log-status payload.
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
  responses:
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    NotFound:
      description: The targeted resource does not exist.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Conflict:
      description: |
        The action cannot proceed in the current state — most commonly,
        the broker is disconnected, or an applet is not in the required
        active/inactive state.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/{device_id}/logs/generate/":
    post:
      tags:
      - logs
      operationId: generateLogBundle
      summary: Request asynchronous log-bundle collection from a broker
      description: |
        Ask the broker to collect a log bundle and upload it to cloud
        storage. The operation is **idempotent**: if a previous bundle
        request for the same broker is still in flight, this call returns
        `LogRequestAlreadyInProgress` rather than enqueuing a second job.

        Once enqueued, poll
        [`getLogBundleStatus`](#operation/getLogBundleStatus) until
        `LogRequestSucceeded`, then download via
        [`downloadLogBundle`](#operation/downloadLogBundle).

        **Required permission:** Data Broker > Broker Service > View/Edit.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Request enqueued (or already in progress).
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/LogBundleGenerateResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Poll the status of a log-bundle request

> Return the status of the most recent log-bundle request for the\
> broker. The `log_collection_time` field is always present (Unix\
> epoch timestamp in milliseconds when the bundle has been collected,\
> `null` otherwise) so clients can rely on a stable response shape\
> regardless of state. `bundle_id` identifies the collected bundle\
> and is `null` until collection succeeds.\
> \
> See the Broker Log Bundle Status Codes table.\
> \
> Use `code` (not `status`) to distinguish states: `status` is `true` only for `LogRequestSucceeded`.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  parameters:
    DeviceIdPath:
      name: device_id
      in: path
      required: true
      description: The broker device identifier as returned by `getBrokers`.
      schema:
        type: string
        minLength: 1
  schemas:
    LogBundleStatusResponse:
      description: 'Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.

        '
      type: object
      required:
      - code
      - status
      - log_collection_time
      properties:
        code:
          type: string
          enum:
          - LogRequestInProgress
          - LogRequestSucceeded
          - LogRequestTimedout
          - LogBundleCollectionInVMFailed
          description: |
            Status of the most recent log-bundle request. See the
            endpoint description for the meaning of each value.
        status:
          type: boolean
          description: |
            `true` only when the bundle is ready for download
            (`LogRequestSucceeded`); `false` for in-progress and all
            failure states. Key off `code` rather than `status` to
            distinguish in-progress from failure.
        log_collection_time:
          type: integer
          format: int64
          nullable: true
          description: |
            Unix epoch timestamp, in milliseconds, of when the broker
            finished collecting the bundle. `null` when the bundle has not
            yet completed (or the request failed before completion).
        bundle_id:
          type: string
          nullable: true
          description: |
            Identifier of the collected bundle, of the form
            `LOGS-<device_id>-<epoch_ms>`. `null` until collection
            succeeds.
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
  responses:
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/{device_id}/logs/status/":
    get:
      tags:
      - logs
      operationId: getLogBundleStatus
      summary: Poll the status of a log-bundle request
      description: |
        Return the status of the most recent log-bundle request for the
        broker. The `log_collection_time` field is always present (Unix
        epoch timestamp in milliseconds when the bundle has been collected,
        `null` otherwise) so clients can rely on a stable response shape
        regardless of state. `bundle_id` identifies the collected bundle
        and is `null` until collection succeeds.

        See the [Broker Log Bundle Status Codes](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/broker-vm-tenant-side/broker-papi-tables#broker-log-bundle-status-codes) table.

        Use `code` (not `status`) to distinguish states: `status` is `true` only for `LogRequestSucceeded`.

        **Required permission:** Data Broker > Broker Service > View/Edit.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Current log-bundle request status.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/LogBundleStatusResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          "$ref": "#/components/responses/Forbidden"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```

## Download the most recent log bundle for a broker

> Stream the most recent log bundle for the broker as a gzipped tar\
> archive (`<device_id>_<epoch_ms>.tar.gz`). Call only after\
> [`getLogBundleStatus`](#operation/getLogBundleStatus) returns\
> `LogRequestSucceeded`; calling earlier yields `4xx`.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.

```yaml
security:
- XDRAuth: []
  XDRAuthToken: []
components:
  securitySchemes:
    XDRAuth:
      type: apiKey
      in: header
      name: Authorization
      description: |
        The tenant API key value, sent as the literal `Authorization`
        header value (no `Bearer ` prefix).
    XDRAuthToken:
      type: apiKey
      in: header
      name: x-xdr-auth-id
      description: |
        The tenant API key identifier corresponding to the value sent in
        `Authorization`.
  parameters:
    DeviceIdPath:
      name: device_id
      in: path
      required: true
      description: The broker device identifier as returned by `getBrokers`.
      schema:
        type: string
        minLength: 1
  responses:
    Unauthorized:
      description: 'Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.

        '
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Forbidden:
      description: |
        Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the
        targeted broker is a cluster member and the operation is rejected
        at that level.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    NotFound:
      description: The targeted resource does not exist.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    Conflict:
      description: |
        The action cannot proceed in the current state — most commonly,
        the broker is disconnected, or an applet is not in the required
        active/inactive state.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
  schemas:
    PapiErrorEnvelope:
      type: object
      description: |
        Top-level wrapper for every non-2xx JSON response. The error
        details are nested inside `reply`.
      required:
      - reply
      properties:
        reply:
          "$ref": "#/components/schemas/PapiErrorResponse"
    PapiErrorResponse:
      type: object
      description: |
        Canonical error envelope returned by every non-2xx response on
        this surface. On the wire it is nested inside the top-level
        `reply` object, e.g. `{"reply": {"description": "..."}}`.
      required:
      - description
      properties:
        description:
          type: string
          description: Human-readable error message.
        errors:
          type: array
          description: |
            Per-field validation failures. Present only on
            `400 Bad Request` responses originating from Pydantic schema
            validation; otherwise omitted.
          items:
            "$ref": "#/components/schemas/PapiFieldError"
    PapiFieldError:
      description: 'One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.

        '
      type: object
      required:
      - field
      - message
      properties:
        field:
          type: string
          description: |
            Dotted path to the offending field within the request body,
            using ` -> ` as separator for nested keys
            (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
        message:
          type: string
          description: Pydantic validation message.
paths:
  "/public_api/v1/brokers/{device_id}/logs/download/":
    get:
      tags:
      - logs
      operationId: downloadLogBundle
      summary: Download the most recent log bundle for a broker
      description: |
        Stream the most recent log bundle for the broker as a gzipped tar
        archive (`<device_id>_<epoch_ms>.tar.gz`). Call only after
        [`getLogBundleStatus`](#operation/getLogBundleStatus) returns
        `LogRequestSucceeded`; calling earlier yields `4xx`.

        **Required permission:** Data Broker > Broker Service > View/Edit.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      responses:
        '200':
          description: Gzipped tar archive of the log bundle.
          headers:
            Content-Disposition:
              description: Attachment filename, `<device_id>_<epoch_ms>.tar.gz`.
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
          "$ref": "#/components/responses/Forbidden"
        '404':
          "$ref": "#/components/responses/NotFound"
        '409':
          "$ref": "#/components/responses/Conflict"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
