# Endpoint Management

Path: Cortex XSIAM APIs > Cortex Platform > Endpoint Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cortex-platform/endpoint-management
Part: 10 of 19
## Downgrade Agents

> Creates a downgrade action that rolls the Cortex XSIAM agent on the specified endpoints back to an earlier version.\
> \
> The target version is defined by an existing distribution, supplied per operating system in `target_distribution_ids`. You can only downgrade to a version that already exists as a distribution on your tenant. Each endpoint keeps its original endpoint ID, so its history, group membership, and policy assignments are preserved after the downgrade completes.\
> \
> A single request can target up to 2,000 endpoints. On success, the response returns a confirmation message that contains the ID of the created action. Use this action ID to track progress in the Action Center or the Endpoints table.\
> \
> **Note:** > A downgrade always requires a host restart to complete. The earlier agent version is only fully installed after the host reboots. Use `reboot_method` to control whether the restart is triggered automatically or left to the logged-on user.\

> \
> **Supported endpoints**\
> \
> Agent downgrade supports Windows endpoints only. `target_distribution_ids` accepts the `windows` key; a request that names macOS or Linux is rejected with an unsupported OS key error.\
> \
> Both the currently installed agent and the target distribution must be version 9.3.0 or later.\
> \
> **Warning:** > Every endpoint in the request must pass all eligibility checks. If even one endpoint is ineligible, the entire request fails with a 400 error and no endpoint is downgraded. The error states the reason for the failure and identifies the endpoint IDs that did not pass.\

> \
> An endpoint is not eligible for downgrade when any of the following apply:\
> \
> - The endpoint does not run Windows.\
> - The endpoint status is not Connected or Disconnected.\
> - The installed agent or the target version is earlier than 9.3.0.\
> - The installed agent version is not higher than the target version.\
> - An upgrade is already in progress on the endpoint.\
> - A downgrade is already pending or in progress on the endpoint.\
> - Auto-upgrade is enabled on the agent. Downgrading would trigger an immediate re-upgrade, so disable auto-upgrade in the applicable policy first.\
> - The agent does not use a standard installation. All VDI installation types are excluded.\
> - The target version is not available for the endpoint's operating system.\
> - A content freeze is in place with a content version that is not valid for the downgrade sequence.\
> - The request crosses release tracks. A Critical Environment (CE) agent can only be downgraded to a CE version, and a regular agent can only be downgraded to a regular version.\
> - The endpoint ID does not exist on the tenant.\
> \
> **Target distribution requirements**\
> \
> Each distribution referenced in `target_distribution_ids` must exist on the tenant and match the operating system key that it is mapped to. The distribution must also be a standalone installer that is enabled, not deleted, in a completed status, and not past end of life.\
> \
> **Availability**\
> \
> The API is not available on Cortex XSIAM high availability secondary tenants.\
> \
> **Required permissions:** Agent Management action permission.\
> \
> **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/v1/endpoints/downgrade":
    post:
      tags:
      - Endpoint Management
      summary: Downgrade Agents
      description: |-
        Creates a downgrade action that rolls the Cortex XSIAM agent on the specified endpoints back to an earlier version.

        The target version is defined by an existing distribution, supplied per operating system in `target_distribution_ids`. You can only downgrade to a version that already exists as a distribution on your tenant. Each endpoint keeps its original endpoint ID, so its history, group membership, and policy assignments are preserved after the downgrade completes.

        A single request can target up to 2,000 endpoints. On success, the response returns a confirmation message that contains the ID of the created action. Use this action ID to track progress in the Action Center or the Endpoints table.

        {% hint style="info" %}
        A downgrade always requires a host restart to complete. The earlier agent version is only fully installed after the host reboots. Use `reboot_method` to control whether the restart is triggered automatically or left to the logged-on user.
        {% endhint %}

        **Supported endpoints**

        Agent downgrade supports Windows endpoints only. `target_distribution_ids` accepts the `windows` key; a request that names macOS or Linux is rejected with an unsupported OS key error.

        Both the currently installed agent and the target distribution must be version 9.3.0 or later.

        {% hint style="warning" %}
        Every endpoint in the request must pass all eligibility checks. If even one endpoint is ineligible, the entire request fails with a 400 error and no endpoint is downgraded. The error states the reason for the failure and identifies the endpoint IDs that did not pass.
        {% endhint %}

        An endpoint is not eligible for downgrade when any of the following apply:

        - The endpoint does not run Windows.
        - The endpoint status is not Connected or Disconnected.
        - The installed agent or the target version is earlier than 9.3.0.
        - The installed agent version is not higher than the target version.
        - An upgrade is already in progress on the endpoint.
        - A downgrade is already pending or in progress on the endpoint.
        - Auto-upgrade is enabled on the agent. Downgrading would trigger an immediate re-upgrade, so disable auto-upgrade in the applicable policy first.
        - The agent does not use a standard installation. All VDI installation types are excluded.
        - The target version is not available for the endpoint's operating system.
        - A content freeze is in place with a content version that is not valid for the downgrade sequence.
        - The request crosses release tracks. A Critical Environment (CE) agent can only be downgraded to a CE version, and a regular agent can only be downgraded to a regular version.
        - The endpoint ID does not exist on the tenant.

        **Target distribution requirements**

        Each distribution referenced in `target_distribution_ids` must exist on the tenant and match the operating system key that it is mapped to. The distribution must also be a standalone installer that is enabled, not deleted, in a completed status, and not past end of life.

        **Availability**

        The API is not available on Cortex XSIAM high availability secondary tenants.

        **Required permissions:** Agent Management action permission.

        **Required license:** Cortex XSIAM Premium or Cortex XSIAM Enterprise. In Cortex NG SIEM, requires endpoints or the Cortex Cloud Runtime Security add-on.
      operationId: postDowngradeAgents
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
        required: true
        description: Downgrade request containing the target endpoint IDs, the distribution to downgrade into per operating system, the reboot method, and an optional maintenance window.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  required:
                  - endpoint_ids
                  - target_distribution_ids
                  - reboot_method
                  additionalProperties: false
                  properties:
                    endpoint_ids:
                      type: array
                      description: List of endpoint IDs to downgrade. A single action can target up to 2,000 endpoints.
                      minItems: 1
                      maxItems: 2000
                      items:
                        type: string
                    target_distribution_ids:
                      type: object
                      description: Dictionary mapping an operating system to the GUID of the distribution to downgrade into. The distribution defines the exact agent version that is installed, and it must match the operating system key that it is mapped to. Only the `windows` key is supported.
                      additionalProperties:
                        type: string
                        description: GUID of the target distribution.
                    reboot_method:
                      type: string
                      description: How the host restarts once the downgrade is ready to complete. Use `manual` to let the logged-on user restart the host at their convenience, or `automatic` to prompt the user and reboot after a short countdown.
                      enum:
                      - automatic
                      - manual
                    timeframe_window:
                      type: object
                      description: Optional maintenance window that limits when the downgrade may run. When omitted, the downgrade may run at any time. If you provide either `start_time` or `end_time`, you must provide both, and the two times must be at least two hours apart.
                      properties:
                        days:
                          type: array
                          description: Days of the week on which the downgrade may run (for example, `Monday`, `Wednesday`).
                          items:
                            type: string
                        start_time:
                          type: string
                          description: Start of the maintenance window, in 24-hour `HH:MM` format. Required when `end_time` is provided. The window must be at least two hours long.
                          pattern: "^([01]\\d|2[0-3]):([0-5]\\d)$"
                        end_time:
                          type: string
                          description: End of the maintenance window, in 24-hour `HH:MM` format. Required when `start_time` is provided. The window must be at least two hours long.
                          pattern: "^([01]\\d|2[0-3]):([0-5]\\d)$"
              required:
              - request_data
      responses:
        '200':
          description: The downgrade action was created. The response is a confirmation message that contains the ID of the created action.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: string
                    description: Confirmation message that contains the numeric ID of the created downgrade action. Use this action ID to track the action in the Action Center or the Endpoints table.
        '400':
          description: Bad Request. The request contains an unknown field, names an unsupported OS key, references an endpoint ID or distribution ID that does not exist, references a distribution that does not match its OS key or is not a valid downgrade target, or includes at least one endpoint that fails an eligibility check. A single ineligible endpoint fails the whole request, and no endpoint is downgraded. The error states the reason for the failure and identifies the endpoint IDs that did not pass.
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
          description: Unauthorized access. User does not have the required license type to run this API, or the agent downgrade feature is not enabled on the tenant.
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

## Upgrade Agents

> Creates an upgrade action for the specified endpoints to upgrade their agents to the target versions.\
> \
> You can specify target versions per operating system and optionally define a timeframe window for the upgrade.\
> \
> **Required license:** Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.

```yaml
paths:
  "/public_api/v1/endpoints/upgrade":
    post:
      tags:
      - Endpoint Management
      summary: Upgrade Agents
      description: |-
        Creates an upgrade action for the specified endpoints to upgrade their agents to the target versions.

        You can specify target versions per operating system and optionally define a timeframe window for the upgrade.

        **Required license:** Cortex XSIAM Premium, or any Cortex XSIAM product with the Cloud Runtime Security or Cloud Posture Security add-ons.
      operationId: postUpgradeAgents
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
        description: Upgrade request containing endpoint IDs, target versions per OS, and an optional upgrade timeframe window.
        content:
          application/json:
            schema:
              type: object
              properties:
                request_data:
                  type: object
                  description: A dictionary containing the API request fields.
                  required:
                  - endpoint_ids
                  - target_versions
                  properties:
                    endpoint_ids:
                      type: array
                      description: List of endpoint IDs to upgrade.
                      minItems: 1
                      items:
                        type: string
                    target_versions:
                      type: object
                      description: 'Dictionary mapping OS types to target agent versions. Valid keys: `windows`, `linux`, `macos`.'
                      additionalProperties:
                        type: string
                    upgrade_timeframe_window:
                      type: object
                      description: Optional timeframe window to schedule the upgrade.
                      properties:
                        upgrade_timeframe_days:
                          type: array
                          description: Days of the week for the upgrade timeframe (for example, `Monday`, `Wednesday`).
                          items:
                            type: string
                        upgrade_timeframe_start_time:
                          type: string
                          description: Start time in 24-hour `HH:MM` format.
                          pattern: "^([01]\\d|2[0-3]):([0-5]\\d)$"
                        upgrade_timeframe_end_time:
                          type: string
                          description: End time in 24-hour `HH:MM` format.
                          pattern: "^([01]\\d|2[0-3]):([0-5]\\d)$"
              required:
              - request_data
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    description: JSON object containing the upgrade action result.
                    properties:
                      summary:
                        type: string
                        description: A summary message of the operation result.
                      details:
                        type: array
                        description: Detailed eligibility or error messages per OS type.
                        items:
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

