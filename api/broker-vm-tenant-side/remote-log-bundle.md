# Remote log bundle
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-tenant-side/remote-log-bundle, xdr-api/broker-vm-tenant-side/remote-log-bundle, cortex-cloud-api/broker-vm-tenant-side/remote-log-bundle

Cloud-orchestrated three-step flow to obtain a log bundle from a remote broker: request generation, poll for completion, then download. For an on-appliance synchronous stream, use the `/public_api/v1/logs` endpoint of the direct Broker API spec.

## Request asynchronous log-bundle collection from a broker

> Ask the broker to collect a log bundle and upload it to cloud\
> storage. The operation is \*\*idempotent\*\*: if a previous bundle\
> request for the same broker is still in flight, this call returns\
> \`LogRequestAlreadyInProgress\` rather than enqueuing a second job.\
> \
> Once enqueued, poll\
> \[\`getLogBundleStatus\`]\(#operation/getLogBundleStatus) until\
> \`LogRequestSucceeded\`, then download via\
> \[\`downloadLogBundle\`]\(#operation/downloadLogBundle).\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[shared B0004 B0005]

Tag `logs`

**POST** `/public_api/v1/brokers/{device_id}/logs/generate/` (generateLogBundle)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Request enqueued (or already in progress).
  - `reply` (`LogBundleGenerateResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `LogBundleGenerateResponse` (object): Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).
  - Payload returned by `generateLogBundle`. The `code` field discriminates between newly-enqueued (`LogRequestSubmitted`) and already-in-flight (`LogRequestAlreadyInProgress`).
  - `code` (string, required, enum: LogRequestSubmitted, LogRequestAlreadyInProgress): `LogRequestSubmitted` — a new bundle request was enqueued. `LogRequestAlreadyInProgress` — a prior request is still in flight and was not duplicated.
  - `status` (boolean, required): Always `true` for this endpoint; reserved for parity with the legacy log-status payload.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## Poll the status of a log-bundle request

[only XSIAM]

> Return the status of the most recent log-bundle request for the\
> broker. The \`log\_collection\_time\` field is always present (Unix\
> epoch timestamp in milliseconds when the bundle has been collected,\
> \`null\` otherwise) so clients can rely on a stable response shape\
> regardless of state. \`bundle\_id\` identifies the collected bundle\
> and is \`null\` until collection succeeds.\
> \
> See the \[Broker Log Bundle Status Codes]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/broker-vm-tenant-side/broker-papi-tables#broker-log-bundle-status-codes) table.\
> \
> Use \`code\` (not \`status\`) to distinguish states: \`status\` is \`true\` only for \`LogRequestSucceeded\`.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[only XDR]

> Return the status of the most recent log-bundle request for the\
> broker. The \`log\_collection\_time\` field is always present (Unix\
> epoch timestamp in milliseconds when the bundle has been collected,\
> \`null\` otherwise) so clients can rely on a stable response shape\
> regardless of state. \`bundle\_id\` identifies the collected bundle\
> and is \`null\` until collection succeeds.\
> \
> See the \[Broker Log Bundle Status Codes]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/broker-vm-tenant-side/broker-papi-tables#broker-log-bundle-status-codes) table.\
> \
> Use \`code\` (not \`status\`) to distinguish states: \`status\` is \`true\` only for \`LogRequestSucceeded\`.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[only CLOUD]

> Return the status of the most recent log-bundle request for the\
> broker. The \`log\_collection\_time\` field is always present (Unix\
> epoch timestamp in milliseconds when the bundle has been collected,\
> \`null\` otherwise) so clients can rely on a stable response shape\
> regardless of state. \`bundle\_id\` identifies the collected bundle\
> and is \`null\` until collection succeeds.\
> \
> See the \[Broker Log Bundle Status Codes]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/broker-vm-tenant-side/broker-papi-tables#broker-log-bundle-status-codes) table.\
> \
> Use \`code\` (not \`status\`) to distinguish states: \`status\` is \`true\` only for \`LogRequestSucceeded\`.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[shared B0004 B0005]

Tag `logs`

**GET** `/public_api/v1/brokers/{device_id}/logs/status/` (getLogBundleStatus)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Current log-bundle request status.
  - `reply` (`LogBundleStatusResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `LogBundleStatusResponse` (object): Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.
  - Payload returned by `getLogBundleStatus`. The `code` field reflects the current state of the log bundle.
  - `bundle_id` (string): Identifier of the collected bundle, of the form `LOGS-<device_id>-<epoch_ms>`. `null` until collection succeeds.
  - `code` (string, required, enum: LogRequestInProgress, LogRequestSucceeded, LogRequestTimedout, LogBundleCollectionInVMFailed): Status of the most recent log-bundle request. See the endpoint description for the meaning of each value.
  - `log_collection_time` (integer int64, required): Unix epoch timestamp, in milliseconds, of when the broker finished collecting the bundle. `null` when the bundle has not yet completed (or the request failed before completion).
  - `status` (boolean, required): `true` only when the bundle is ready for download (`LogRequestSucceeded`); `false` for in-progress and all failure states. Key off `code` rather than `status` to distinguish in-progress from failure.
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.

## Download the most recent log bundle for a broker

> Stream the most recent log bundle for the broker as a gzipped tar\
> archive (\`\<device\_id>\_\<epoch\_ms>.tar.gz\`). Call only after\
> \[\`getLogBundleStatus\`]\(#operation/getLogBundleStatus) returns\
> \`LogRequestSucceeded\`; calling earlier yields \`4xx\`.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[shared B0004 B0005]

Tag `logs`

**GET** `/public_api/v1/brokers/{device_id}/logs/download/` (downloadLogBundle)
Path parameters: `device_id` (string, minLength 1, required): The broker device identifier as returned by `getBrokers`.
Responses:
- 200: Gzipped tar archive of the log bundle.
  - header `Content-Disposition` (string): Attachment filename, `<device_id>_<epoch_ms>.tar.gz`.
  - (string binary): Raw bytes of the gzipped tar archive.
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission, or the targeted broker is a cluster member and the operation is rejected at that level.
  - `PapiErrorEnvelope`
- 404: The targeted resource does not exist.
  - `PapiErrorEnvelope`
- 409: The action cannot proceed in the current state — most commonly, the broker is disconnected, or an applet is not in the required active/inactive state.
  - `PapiErrorEnvelope`
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
