# Actions

Path: Cortex Cloud APIs > Broker VM (Tenant-Side) > Actions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/actions
Server: https://api-{fqdn}
API version: 1.0.0
Poll the status of asynchronous actions that mutating broker endpoints return (e.g., edit, set applet config, lifecycle).

## Poll the status of an asynchronous broker action

> Return the current status of an action previously enqueued by an\
> edit, applet, or lifecycle endpoint. Callers should poll with\
> moderate backoff; typical actions complete in seconds, slow ones\
> (upgrade, applet activation requiring image pull) in minutes.\
> \
> An unknown or expired `action_id` does not return `404`; the\
> response is `200` with `status: NOT_AVAILABLE`.\
> \
> See the Action Statuses table.\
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
  schemas:
    ActionStatusResponse:
      description: 'Status payload returned by `getActionStatus`. The single `status` field reflects the current state of the asynchronous broker action.

        '
      type: object
      required:
      - status
      properties:
        status:
          "$ref": "#/components/schemas/BrokerActionStatus"
    BrokerActionStatus:
      type: string
      description: Possible states of an asynchronous broker action.
      enum:
      - SUBMITTED
      - IN_PROGRESS
      - COMPLETED
      - UP_TO_DATE
      - FAILED
      - NOT_AVAILABLE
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
    InternalServerError:
      description: Unexpected server-side failure.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
paths:
  "/public_api/v1/brokers/action_status/{action_id}/":
    get:
      tags:
      - actions
      operationId: getActionStatus
      summary: Poll the status of an asynchronous broker action
      description: |
        Return the current status of an action previously enqueued by an
        edit, applet, or lifecycle endpoint. Callers should poll with
        moderate backoff; typical actions complete in seconds, slow ones
        (upgrade, applet activation requiring image pull) in minutes.

        An unknown or expired `action_id` does not return `404`; the
        response is `200` with `status: NOT_AVAILABLE`.

        See the [Action Statuses](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/broker-vm-tenant-side/broker-papi-tables#action-statuses) table.

        **Required permission:** Data Broker > Broker Service > View/Edit.
      parameters:
      - name: action_id
        in: path
        required: true
        description: The opaque action identifier returned by a prior mutating call.
        schema:
          type: string
          minLength: 1
      responses:
        '200':
          description: Current action status.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/ActionStatusResponse"
        '401':
          "$ref": "#/components/responses/Unauthorized"
        '403':
          description: |
            Authenticated caller lacks the **Data Broker > Broker Service > View/Edit** permission.
            (This read-only poll endpoint performs no cluster-member
            check, so the shared cluster-member `403` wording does not
            apply here.)
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    "$ref": "#/components/schemas/PapiErrorResponse"
        '500':
          "$ref": "#/components/responses/InternalServerError"
```
