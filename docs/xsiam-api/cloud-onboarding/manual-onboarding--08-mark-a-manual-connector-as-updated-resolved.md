# Manual Onboarding

Path: Cortex XSIAM APIs > Cloud Onboarding > Manual Onboarding
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-onboarding/manual-onboarding
Part: 8 of 11
## Mark a manual connector as updated/resolved

> Mark a manually-onboarded connector as updated and resolved by its connector ID. Call this endpoint after you have re-deployed the updated authentication template in your CSP following an edit operation. This signals to Cortex that the manual changes have been applied and clears the pending-update state on the connector.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/manual_update_and_resolve":
    post:
      tags:
      - Manual onboarding
      summary: Mark a manual connector as updated/resolved
      description: |-
        Mark a manually-onboarded connector as updated and resolved by its connector ID. Call this endpoint after you have re-deployed the updated authentication template in your CSP following an edit operation. This signals to Cortex that the manual changes have been applied and clears the pending-update state on the connector.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/ManualUpdateAndResolveRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/BaseResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: manualUpdateAndResolve
components:
  schemas:
    ManualUpdateAndResolveRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            instance_id:
              type: string
              description: The connector GUID. Must be exactly 32 characters.
              minLength: 32
              maxLength: 32
          required:
          - instance_id
          description: Identifies the manually-onboarded connector to mark as updated/resolved. Call this after re-deploying the updated authentication template in your CSP.
    BaseResponse:
      type: object
      properties:
        reply:
          type: object
          description: The main payload of the response, containing operation-specific data.
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: string
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: string
              description: Extra information about the error
  responses:
    BadRequest:
      description: Bad Request
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    ValidationError:
      description: Invalid Client Request Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
```

## Resolve the relevant additional security capabilities for a connector

> Resolve the additional security capabilities available for a given cloud provider, scope, and partition combination, based on your tenant's license. Use this endpoint before onboarding to determine which `additional_capabilities` fields are valid for your configuration.\
> \
> The response returns two lists:\
> \
> - `additional_capabilities` — capability keys you can set to `true` in `InstanceAdditionalCapabilities` (for example `agentless_disk_scanning`, `registry_scanning`).\
> - `collection_configuration` — collection-configuration keys available for the connector (for example `audit_logs`).\
> \
> **CSP and license constraints apply.** For example, DSPM is not available for Azure in the `GOV` partition; OCI Standard license restricts which capabilities are allowed. See the overview for the full capability matrix.\
> \
> **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.

```yaml
paths:
  "/public_api/v1/cloud_onboarding/resolve_connector_security_capabilities":
    post:
      tags:
      - Manual onboarding
      summary: Resolve the relevant additional security capabilities for a connector
      description: |-
        Resolve the additional security capabilities available for a given cloud provider, scope, and partition combination, based on your tenant's license. Use this endpoint before onboarding to determine which `additional_capabilities` fields are valid for your configuration.

        The response returns two lists:

        - `additional_capabilities` — capability keys you can set to `true` in `InstanceAdditionalCapabilities` (for example `agentless_disk_scanning`, `registry_scanning`).
        - `collection_configuration` — collection-configuration keys available for the connector (for example `audit_logs`).

        **CSP and license constraints apply.** For example, DSPM is not available for Azure in the `GOV` partition; OCI Standard license restricts which capabilities are allowed. See the overview for the full capability matrix.

        **Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on. In Cortex XSIAM Enterprise Plus, requires the Data Collection add-on.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/GetRelevantAdditionalCapabilitiesRequestData"
      responses:
        '200':
          description: Successful Response
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/GetRelevantAdditionalCapabilitiesResponse"
        '400':
          "$ref": "#/components/responses/BadRequest"
        '422':
          "$ref": "#/components/responses/ValidationError"
        '500':
          "$ref": "#/components/responses/InternalServerError"
      operationId: resolveConnectorSecurityCapabilities
components:
  schemas:
    GetRelevantAdditionalCapabilitiesRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            cloud_provider:
              type: string
              enum:
              - AWS
              - GCP
              - AZURE
              - OCI
              - ALIBABA_CLOUD
              - IBM_CLOUD
              description: The cloud service provider.
            scope:
              type: string
              enum:
              - ORGANIZATION
              - ACCOUNT_GROUP
              - ACCOUNT
              description: The connector scope.
            cloud_partition:
              type: string
              enum:
              - COMMERCIAL
              - GOV
              description: The cloud partition. Defaults to COMMERCIAL. `GOV` is supported for AWS, Azure, and GCP (Assured Workloads) on FedRAMP-certified tenants only.
              default: COMMERCIAL
          required:
          - cloud_provider
          - scope
          description: Parameters that define the connector configuration to resolve capabilities for. The returned capability list is filtered by your tenant's license and the CSP/partition/scope combination.
    GetRelevantAdditionalCapabilitiesResponse:
      type: object
      properties:
        reply:
          type: object
          description: The available additional capabilities and collection-configuration keys for the given provider/scope, based on the tenant's license.
          properties:
            additional_capabilities:
              type: array
              description: List of available capability keys.
              items:
                type: string
            collection_configuration:
              type: array
              description: List of available collection-configuration keys (for example audit_logs). Omitted when none are available.
              items:
                type: string
    BaseError:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: string
              description: Error code
            err_msg:
              type: string
              description: Error message
            err_extra:
              type: string
              description: Extra information about the error
  responses:
    BadRequest:
      description: Bad Request
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    ValidationError:
      description: Invalid Client Request Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
    InternalServerError:
      description: Internal Server Error
      content:
        application/json:
          schema:
            "$ref": "#/components/schemas/BaseError"
```

