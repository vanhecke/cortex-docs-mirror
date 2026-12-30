# Data Sources

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Data Sources
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/data-sources
Part: 5 of 5
## Delete an AppSec Data Source

> Delete the specified data source instance from your Cortex environment.\
> \
> > **Required license:** \
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/data_source_instances/{id}":
    delete:
      tags:
      - Data Sources
      summary: Delete an AppSec Data Source
      description: "Delete the specified data source instance from your Cortex environment.\n\n> **Required license:** \n>\n> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus."
      operationId: DeleteDataSourceInstance
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      - name: id
        description: Unique ID of the data source instance to delete.
        in: path
        required: true
        schema:
          type: string
      responses:
        '204':
          description: No content
```

## 3rd Party AppSec Collector

> Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector.\
> \
> The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies.\
> \
> \
> > #### Required license:\
> >\
> > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.\
> \
> ### Prerequisites\
> 1. **Permissions**: The following Cortex Cloud user roles or RBAC permissions are required:\
>     - **User roles:**\
>         - Cortex Cloud Instance Administrator\
>         - AppSec Administrator\
>     - **RBAC:**\
>         - **View/Edit** permissions for **Data Sources** configurations are required when not using a dedicated user role.\
> 2. **Repository Identification**: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters:\
>     - `repository_id`— The repository asset ID. This is the `id` field (SHA-256 hash format) returned by the Get repositories endpoint.\
>     - `repository_url` — The repository URL (for example, `https://github.com/owner/repo`).\
>     -  Either `repository_id` or `repository_url` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error.\
> 3. **SARIF specifications:** The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. \
> \
> Field | Required | Description\
> ---------|----------|---------\
>  `version` | Yes | Must be "2.1.0"\
>  `tool.driver.name` | Yes | Analysis tool name\
>  `driver.rules` or `extensions[].rules` | Yes | At least one rule definition\
>  `results[].ruleId`| Yes | Must match a defined rule `id`\
>  `results[].message.text`| Yes | Finding description\
>  `results[].locations[].physicalLocation.artifactLocation.uri`| Yes | File path\
>  `results[].locations[].physicalLocation.region.startLine` | Yes | Line number\
>  `results[].level`| Yes | `error` \| `warning` \| `note` \| `none`. Defaults to `High`\
> \
> \
> \
> ### Limitations\
> - **Maximum file size**: **10 MB** per request.\
> - **SARIF version**: Only SARIF **v2.1.0** is supported. Files with invalid formats or schema will return a 400 error.

```yaml
security: []
paths:
  "/public_api/appsec/v1/collectors/{collectorId}":
    post:
      summary: 3rd Party AppSec Collector
      tags:
      - Data Sources
      responses:
        '201':
          description: Returned when the SARIF file is accepted and the ingestion process has started.
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    description: Ingestion status.
                    type: string
                    enum:
                    - INGESTED
                    - PARTIALLY_VALID
                  message:
                    type: string
                    description: Human-readable result message including the number of findings to be ingested.
        '400':
          description: Bad Request
          content:
            application/json:
              schema:
                type: object
                description: Error response for validation failures or bad requests.
                properties:
                  status:
                    type: string
                    description: Status of the request (for example, `INVALID`, `INGESTED_FAILED`).
                  message:
                    type: string
                    description: Human-readable error message.
                  errorCode:
                    type: string
                    description: Error code identifying the type of error.
        '403':
          description: |-
            Forbidden

            The API key lacks required permissions. Required role: Instance Admin, AppSec Admin, or Data Sources edit permission.
          content:
            application/json:
              schema:
                type: object
                properties:
                  reply:
                    type: object
                    properties:
                      err_code:
                        type: integer
                        description: Error code identifying the type of error.
                      err_msg:
                        type: string
                        description: Human-readable error message.
                      err_extra:
                        type: string
        '404':
          description: Not Found
          content:
            application/json:
              schema:
                type: object
                properties:
                  errorCode:
                    type: string
                    description: Error code identifying the type of error.
                  message:
                    type: string
                    description: Human-readable error message.
        '503':
          description: Service Unavailable. Returned when the collector is disabled.
      operationId: uploadSarifFindings
      description: "Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector.\n\nThe Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies.\n\n\n> #### Required license:\n>\n> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.\n\n### Prerequisites\n1. **Permissions**: The following Cortex Cloud user roles or RBAC permissions are required:\n    - **User roles:**\n        - Cortex Cloud Instance Administrator\n        - AppSec Administrator\n    - **RBAC:**\n        - **View/Edit** permissions for **Data Sources** configurations are required when not using a dedicated user role.\n2. **Repository Identification**: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters:\n    - `repository_id`— The repository asset ID. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint.\n    - `repository_url` — The repository URL (for example, `https://github.com/owner/repo`).\n    -  Either `repository_id` or `repository_url` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error.\n3. **SARIF specifications:** The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. \n\nField | Required | Description\n---------|----------|---------\n `version` | Yes | Must be \"2.1.0\"\n `tool.driver.name` | Yes | Analysis tool name\n `driver.rules` or `extensions[].rules` | Yes | At least one rule definition\n `results[].ruleId`| Yes | Must match a defined rule `id`\n `results[].message.text`| Yes | Finding description\n `results[].locations[].physicalLocation.artifactLocation.uri`| Yes | File path\n `results[].locations[].physicalLocation.region.startLine` | Yes | Line number\n `results[].level`| Yes | `error` \\| `warning` \\| `note` \\| `none`. Defaults to `High`\n\n\n\n### Limitations\n- **Maximum file size**: **10 MB** per request.\n- **SARIF version**: Only SARIF **v2.1.0** is supported. Files with invalid formats or schema will return a 400 error.\n"
      parameters:
      - schema:
          type: string
        in: query
        name: repository_id
        required: true
        description: The asset ID of the target repository. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. At least one of repository_url or repository_id must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.
      - schema:
          type: string
        in: query
        name: repository_url
        required: true
        description: The URL of the target repository. At least one of `repository_url` or `repository_id` must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.
      - schema:
          type: string
        in: query
        name: branch
        description: Optional. Branch name to associate findings with. Defaults to the repository's default branch when omitted.
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties: {}
        description: A SARIF v2.1.0 document that contains SAST scan results. The file must strictly adhere to the SARIF v2.1.0 specification. The maximum file size is 10 MB. For an example, see **Request sample**.
```
