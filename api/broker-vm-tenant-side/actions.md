# Actions
Applies to: XSIAM XDR CLOUD
src: xsiam-api/broker-vm-tenant-side/actions, xdr-api/broker-vm-tenant-side/actions, cortex-cloud-api/broker-vm-tenant-side/actions

Poll the status of asynchronous actions that mutating broker endpoints return (e.g., edit, set applet config, lifecycle).

## Poll the status of an asynchronous broker action

[only XSIAM]

> Return the current status of an action previously enqueued by an\
> edit, applet, or lifecycle endpoint. Callers should poll with\
> moderate backoff; typical actions complete in seconds, slow ones\
> (upgrade, applet activation requiring image pull) in minutes.\
> \
> An unknown or expired \`action\_id\` does not return \`404\`; the\
> response is \`200\` with \`status: NOT\_AVAILABLE\`.\
> \
> See the \[Action Statuses]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/broker-vm-tenant-side/broker-papi-tables#action-statuses) table.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[only XDR]

> Return the current status of an action previously enqueued by an\
> edit, applet, or lifecycle endpoint. Callers should poll with\
> moderate backoff; typical actions complete in seconds, slow ones\
> (upgrade, applet activation requiring image pull) in minutes.\
> \
> An unknown or expired \`action\_id\` does not return \`404\`; the\
> response is \`200\` with \`status: NOT\_AVAILABLE\`.\
> \
> See the \[Action Statuses]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/broker-vm-tenant-side/broker-papi-tables#action-statuses) table.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[only CLOUD]

> Return the current status of an action previously enqueued by an\
> edit, applet, or lifecycle endpoint. Callers should poll with\
> moderate backoff; typical actions complete in seconds, slow ones\
> (upgrade, applet activation requiring image pull) in minutes.\
> \
> An unknown or expired \`action\_id\` does not return \`404\`; the\
> response is \`200\` with \`status: NOT\_AVAILABLE\`.\
> \
> See the \[Action Statuses]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/broker-vm-tenant-side/broker-papi-tables#action-statuses) table.\
> \
> \*\*Required permission:\*\* Data Broker > Broker Service > View/Edit.

[/only]

[shared B0004 B0005]

Tag `actions`

**GET** `/public_api/v1/brokers/action_status/{action_id}/` (getActionStatus)
Path parameters: `action_id` (string, minLength 1, required): The opaque action identifier returned by a prior mutating call.
Responses:
- 200: Current action status.
  - `reply` (`ActionStatusResponse`, required)
- 401: Missing or invalid `Authorization` / `x-xdr-auth-id` credentials.
  - `PapiErrorEnvelope`
- 403: Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission. (This read-only poll endpoint performs no cluster-member check, so the shared cluster-member `403` wording does not apply here.)
  - `reply` (`PapiErrorResponse`, required)
- 500: Unexpected server-side failure.
  - `PapiErrorEnvelope`

Schemas:
- `ActionStatusResponse` (object): Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.
  - Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.
  - `status` (`BrokerActionStatus`, required)
- `PapiErrorEnvelope` (object): Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - Top-level wrapper for every non-2xx JSON response. The error details are nested inside `reply`.
  - `reply` (`PapiErrorResponse`, required)
- `PapiErrorResponse` (object): Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - Canonical error envelope returned by every non-2xx response on this surface. On the wire it is nested inside the top-level `reply` object, e.g. `{"reply": {"description": "..."}}`.
  - `description` (string, required): Human-readable error message.
  - `errors` (array of `PapiFieldError`): Per-field validation failures. Present only on `400 Bad Request` responses originating from Pydantic schema validation; otherwise omitted.
- `BrokerActionStatus` (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.
  - (string, enum: SUBMITTED, IN_PROGRESS, COMPLETED, UP_TO_DATE, FAILED, NOT_AVAILABLE): Possible states of an asynchronous broker action.
- `PapiFieldError` (object): One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - One entry in the `errors` array of a `400 Bad Request` response — a Pydantic per-field validation failure.
  - `field` (string, required): Dotted path to the offending field within the request body, using ` -> ` as separator for nested keys (e.g., `proxy -> type`, `upgrade_window -> days -> 0`).
  - `message` (string, required): Pydantic validation message.
