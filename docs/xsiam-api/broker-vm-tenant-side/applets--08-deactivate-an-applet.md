# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 8 of 9

## Deactivate an applet

> Deactivate a currently-active applet on a broker. The optional\
> request body carries `save_config=true|false` to control whether\
> the broker retains the prior applet config (so a subsequent\
> `activate` without a body restores it). Default is `true`.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — invalid `applet_name`.\
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — broker is disconnected, or applet is not active.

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
    AppletNamePath:
      name: applet_name
      in: path
      required: true
      description: |
        PAPI applet identifier. The set is closed; an unknown value
        yields `400`. Each applet's request and GET-response shapes are
        defined by the matching `<Applet>Config` and
        `<Applet>GetConfigResponse` schemas under `components/schemas/`.
      schema:
        "$ref": "#/components/schemas/AppletName"
  schemas:
    AppletName:
      type: string
      description: |
        Closed set of supported PAPI applet identifiers. Each applet has
        its own request and response schema, keyed by this value.
      enum:
      - syslog
      - kafka
      - db
      - ftp
      - file
      - csv
      - wec
      - netflow
      - network_mapper
      - local_agent_settings
    AppletDeactivateRequest:
      type: object
      additionalProperties: false
      description: |
        Optional body for [`deactivateApplet`](#operation/deactivateApplet).
        The body itself is optional; when absent or `save_config` is
        omitted, the broker preserves the applet's prior configuration so
        a later `activate` without a body restores it.
      properties:
        save_config:
          type: boolean
          default: true
          description: |
            `true` (default) — preserve the applet's current configuration
            for later reactivation. `false` — drop the configuration; a
            subsequent `activate` requires a full body.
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
    BadRequest:
      description: |
        Request validation failed. `errors` is present when the failure
        originates from Pydantic schema validation; otherwise only
        `description` is populated.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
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
  "/public_api/v1/brokers/{device_id}/applets/{applet_name}/deactivate/":
    post:
      tags:
      - applets
      operationId: deactivateApplet
      summary: Deactivate an applet
      description: |
        Deactivate a currently-active applet on a broker. The optional
        request body carries `save_config=true|false` to control whether
        the broker retains the prior applet config (so a subsequent
        `activate` without a body restores it). Default is `true`.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `400 Bad Request` — invalid `applet_name`.
        - `404 Not Found` — broker is unknown.
        - `409 Conflict` — broker is disconnected, or applet is not active.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      - "$ref": "#/components/parameters/AppletNamePath"
      requestBody:
        required: false
        description: |
          Optional. When absent, defaults to `save_config: true` —
          preserve the applet's prior configuration so a subsequent
          `activate` without a body restores it.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/AppletDeactivateRequest"
      responses:
        '200':
          description: Applet deactivation accepted.
          content:
            application/json:
              schema:
                type: object
                required:
                - reply
                properties:
                  reply:
                    type: object
                    description: Handler-specific acknowledgement payload.
                    additionalProperties: true
        '400':
          "$ref": "#/components/responses/BadRequest"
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

## Download the WEC/WEF client certificate as a PFX archive

> Issue and stream the WEF (Windows Event Forwarder) client\
> certificate for a broker as a PFX archive, encrypted with the\
> export password the caller supplies in the request body. The PFX\
> is intended to be installed on the Windows hosts that will\
> forward events to the broker's WEC subscription manager.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — `password` is shorter than 5 characters or\
>   contains no special character.\
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — WEC applet is not active on the broker, or the\
>   stored certificate material was generated on a Broker VM\
>   version that does not support the export shape this endpoint\
>   uses.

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
    DownloadWefCertRequest:
      description: 'Body for `downloadWefCert`. The `password` (min 5 chars, at least one special character), nested inside `request_data`, is the PFX export password.

        '
      type: object
      additionalProperties: false
      required:
      - request_data
      properties:
        request_data:
          type: object
          additionalProperties: false
          required:
          - password
          properties:
            password:
              type: string
              format: password
              minLength: 5
              description: |
                Export password applied to the PFX archive returned to the
                caller. The password protects the embedded private key on
                the wire. Must be at least 5 characters and contain at
                least one special character.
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
    BadRequest:
      description: |
        Request validation failed. `errors` is present when the failure
        originates from Pydantic schema validation; otherwise only
        `description` is populated.
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/PapiErrorEnvelope"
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
  "/public_api/v1/brokers/{device_id}/applets/wec/wef_cert/":
    post:
      tags:
      - applets
      operationId: downloadWefCert
      summary: Download the WEC/WEF client certificate as a PFX archive
      description: |
        Issue and stream the WEF (Windows Event Forwarder) client
        certificate for a broker as a PFX archive, encrypted with the
        export password the caller supplies in the request body. The PFX
        is intended to be installed on the Windows hosts that will
        forward events to the broker's WEC subscription manager.

        **Required permission:** Data Broker > Broker Service > View/Edit.

        - `400 Bad Request` — `password` is shorter than 5 characters or
          contains no special character.
        - `404 Not Found` — broker is unknown.
        - `409 Conflict` — WEC applet is not active on the broker, or the
          stored certificate material was generated on a Broker VM
          version that does not support the export shape this endpoint
          uses.
      parameters:
      - "$ref": "#/components/parameters/DeviceIdPath"
      requestBody:
        required: true
        description: |
          Carries the export `password` (minimum 5 characters) that
          encrypts the PFX archive returned in the response stream.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/DownloadWefCertRequest"
      responses:
        '200':
          description: PFX archive containing the WEF client certificate.
          headers:
            Content-Disposition:
              description: Attachment filename, `<broker-name>-wef-cert.pfx`.
              schema:
                type: string
          content:
            application/octet-stream:
              schema:
                type: string
                format: binary
                description: Raw bytes of the PFX archive.
        '400':
          "$ref": "#/components/responses/BadRequest"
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

